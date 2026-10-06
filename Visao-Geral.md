# Visão Geral

## 1. Organização top-down

O Ouve.AI é um **monolito modular em camadas**, com um front-end SPA separado. Um único deploy de back-end e um único banco de dados atendem todos os módulos. Para uma equipe de 4 pessoas e prazo curto, isso evita o custo de rede, orquestração e observabilidade distribuída dos microsserviços, sem abrir mão de isolamento entre responsabilidades.

```mermaid
flowchart TB
    U[Usuário] --> FE

    subgraph FE[Front-end · React SPA]
        direction LR
        F1[Dashboard] --- F2[Filtro de Audição] --- F3[Player] --- F4[Quiz / Desafios]
    end

    FE -- "HTTPS / REST + JSON (JWT)" --> API

    subgraph API[Back-end · FastAPI · monolito modular]
        direction TB
        subgraph MOD[modules]
            direction LR
            AUTH[auth] --- USERS[users] --- CAT[catalog] --- FIL[filters]
            AUD[audio] --- PLY[player] --- ASS[assessments]
        end
        subgraph INT[integrations]
            direction LR
            TTS[tts] --- LLM[llm] --- NLP[nlp] --- STO[storage]
        end
        CORE[core: config, db, security, DI]
        MOD --> INT
        MOD --> CORE
    end

    API --> DB[(PostgreSQL)]
    STO --> OBJ[(Armazenamento de objetos S3)]
    TTS --> EXT1[[API de TTS multilíngue]]
    LLM --> EXT2[[API de LLM]]
```

### Módulos

| Módulo | Responsabilidade |
|---|---|
| `auth` | Cadastro, login, emissão e renovação de tokens JWT |
| `users` | Perfil, preferências e nível do usuário |
| `catalog` | Histórias, capítulos, segmentos de texto e anotações NLP |
| `filters` | Perfis de Filtro de Audição (regras de troca de idioma) |
| `audio` | Geração do áudio misturado, cache e entrega por streaming |
| `player` | Progresso de reprodução, retomada e histórico |
| `assessments` | Teste de nivelamento, quizzes, desafios e cálculo de nível |
| `integrations` | Adaptadores para TTS, LLM, NLP e armazenamento |
| `core` | Configuração, conexão com o banco, segurança e injeção de dependências |

## 2. Regras de comunicação entre módulos

Cada módulo contém as camadas **Router** (HTTP e validação), **Service** (regras de negócio) e **Repository** (acesso ao banco), além de `schemas` e `models`.

1. **Fluxo de camadas:** Router → Service → Repository. Uma camada só chama a imediatamente inferior; o Router nunca acessa o Repository.
2. **Entre módulos, só via Service.** O módulo `audio` chama `CatalogService` e `FilterService`, nunca os repositórios deles. Isso evita acoplamento ao esquema de dados alheio.
3. **Dependências permitidas (sem ciclos):**

```mermaid
flowchart LR
    audio --> catalog
    audio --> filters
    audio --> integrations
    player --> catalog
    player --> audio
    assessments --> catalog
    assessments --> users
    filters --> users
    catalog --> integrations
    users --> core
    auth --> users
    auth --> core
```

4. **Integrações externas só pela camada `integrations`**, atrás de interfaces (ver padrão Adapter). Nenhum Service importa SDK de fornecedor diretamente.
5. **Operações longas são assíncronas:** a geração de áudio responde `202 Accepted` e o front acompanha o status do segmento (`pending → generating → ready`) por polling. No MVP usa-se `BackgroundTasks` do FastAPI; se virar gargalo, o módulo `audio` já está isolado para virar um worker (ARQ + Redis).
6. **Contrato front–back** definido pelo OpenAPI/Swagger gerado pelo FastAPI.
7. **Front-end:** uma pasta por feature (`auth`, `home`, `filters`, `player`, `quiz`), espelhando os módulos do back-end.

## 3. Padrão arquitetural e adaptação

**Padrão:** arquitetura em camadas aplicada de forma **modular (fatias verticais)**. Não é a versão clássica com camadas globais (uma camada de apresentação, uma de negócio e uma de dados para o sistema todo).

**Adaptações para o Ouve.AI:**

- A camada é repetida **dentro de cada módulo**, e não globalmente, para que cada integrante trabalhe em um módulo com poucos conflitos de merge.
- Foi adicionada uma camada transversal, `integrations`, que isola tudo que é externo (TTS, LLM, NLP, storage). É nela que se concentra a variabilidade do sistema.
- O processamento pesado (NLP + TTS) fica em um **pipeline** dentro do módulo `audio`, exposto por uma Facade.
- O banco é único e compartilhado, mas cada tabela pertence a um módulo, que é o único autorizado a escrevê-la.

## 4. Bibliotecas e componentes de terceiros

| Componente | Uso |
|---|---|
| FastAPI, Pydantic v2 | API assíncrona, validação e documentação |
| SQLAlchemy 2.0, Alembic | ORM e migrações |
| spaCy (`en_core_web_sm`, `pt_core_news_sm`) | Tokenização, lematização, classes gramaticais e dependências sintáticas (detectar phrasal verbs pela relação verbo + partícula) |
| `wordfreq` ou lista CEFR/Oxford | Classificar a dificuldade de palavras por frequência/nível |
| argon2-cffi, python-jose / PyJWT | Hash de senha e tokens |
| boto3 (S3 compatível) | Acesso ao armazenamento de objetos |
| pydub / ffmpeg | Concatenar trechos, crossfade e normalização de volume |
| httpx | Cliente HTTP assíncrono para APIs externas |
| React, Vite, TypeScript, Tailwind | Interface |
| TanStack Query, Zustand | Dados do servidor e estado do player |
| Howler.js ou `HTMLAudioElement` | Reprodução de áudio |

## 5. Comunicação com outros sistemas

| Sistema externo | Protocolo | Finalidade | Observação |
|---|---|---|---|
| Provedor de TTS multilíngue (Azure Neural, OpenAI TTS ou ElevenLabs) | HTTPS/REST | Gerar fala nos dois idiomas com a mesma voz | Atrás de `TTSProvider` |
| Provedor de LLM (GPT-4o-mini, Gemini Flash ou Claude Haiku) | HTTPS/REST, saída JSON | Traduzir termos, classificar nível, gerar quizzes | Atrás de `LLMProvider` |
| Armazenamento de objetos (Cloudflare R2 ou Supabase Storage) | API S3 | Guardar áudios | Links assinados para streaming |
| PostgreSQL gerenciado (Neon ou Supabase) | TCP/SQL | Persistência relacional | |

## 6. Ideia central: como o áudio misto é produzido

O processamento se divide em duas etapas, para que a reprodução seja rápida e o custo de TTS fique sob controle:

1. **Anotação (uma vez por história).** O texto é dividido em segmentos (frases). O NLP marca, em cada segmento, os trechos candidatos à troca: phrasal verbs, palavras por nível de dificuldade e a tradução de cada um. Isso é salvo no banco.
2. **Composição (por filtro do usuário).** Dado o Filtro de Audição, o sistema escolhe quais trechos trocar e monta, para cada frase, **um único texto com marcação SSML de idioma** (por exemplo, `<lang xml:lang="en-US">turn off</lang>` dentro de uma frase em português). Uma única chamada ao TTS, com o mesmo `voice_id`, produz a frase inteira com entonação contínua. Assim a troca é natural e dispensa colar áudios soltos.

O áudio de cada frase é guardado com **chave de cache = hash(texto composto + voz + idioma-base)**. Usuários com filtros que gerem a mesma frase reaproveitam o arquivo, e a geração acontece frase a frase (a primeira é gerada antes e já toca enquanto as seguintes são produzidas).

> Se o provedor escolhido não suportar troca de idioma dentro de uma mesma chamada, a alternativa é gerar cada trecho separadamente com o mesmo `voice_id` e uni-los com crossfade curto. A interface `AudioComposer` abstrai as duas estratégias.
