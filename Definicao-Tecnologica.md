# Definição Tecnológica

## 1. Tecnologias adotadas

| Camada | Escolha | Por quê | Alternativa |
|---|---|---|---|
| **Back-end** | Python 3.12 + FastAPI + Pydantic v2 | Assíncrono nativo, útil para chamar TTS e LLM sem bloquear. Validação automática e Swagger gratuito: front e back combinam o contrato pela documentação. Python também dá acesso direto às bibliotecas de NLP. | Django REST |
| **NLP** | spaCy (EN e PT) + `wordfreq`/lista CEFR | Detecta phrasal verbs (verbo + partícula pela análise de dependências) e classifica a dificuldade de palavras. Roda local, sem custo por chamada. | NLTK; LLM para tudo (mais caro e mais lento) |
| **LLM** | Modelo econômico (GPT-4o-mini, Gemini Flash ou Claude Haiku), saída em JSON | Tradução contextual dos trechos marcados e geração de quizzes. Não exige modelo grande. | Tradutor tradicional |
| **TTS** | Voz multilíngue (Azure Neural, OpenAI TTS ou ElevenLabs) | O requisito de **mesma voz nos dois idiomas** restringe a escolha a vozes multilíngues. Azure aceita troca de idioma inline por SSML. Confirmar preços e plano gratuito antes de fechar. | Dois TTS distintos (viola o requisito de voz única) |
| **Front-end** | React + Vite + TypeScript + Tailwind | SPA autenticada, sem necessidade de SEO, então o SSR do Next.js seria complexidade extra. Maior ecossistema, build rápido, TypeScript pega erros de contrato com a API. | Next.js, Flutter |
| **Player** | `HTMLAudioElement` (ou Howler.js) | Pausa, 15 s para frente/trás e velocidade (`playbackRate`) já existem nativamente. Dois elementos de áudio permitem pré-carregar o próximo segmento. | Web Audio API (mais controle, mais código) |
| **Estado no front** | TanStack Query + Zustand | TanStack Query cuida do cache e do polling de status da geração; Zustand guarda o estado do player com pouco código. | Context API |
| **Banco** | PostgreSQL | Dados relacionais (usuário → histórias → segmentos → anotações → filtros → progresso). JSONB para regras de filtro e perguntas de quiz. Plano gratuito em Neon ou Supabase. | SQLite só em desenvolvimento |
| **ORM/migrações** | SQLAlchemy 2.0 + Alembic | Padrão de fato com FastAPI. O Alembic versiona o schema e evita conflitos entre os 4 integrantes. | SQLModel |
| **Autenticação** | JWT (access + refresh) + argon2 | Stateless, simples em FastAPI, sem serviço externo. | Supabase Auth |
| **Áudio gerado** | Cloudflare R2 (ou Supabase Storage) | Compatível com S3, plano gratuito generoso e sem cobrança de saída de dados, o que importa em streaming. Áudio não deve ir no banco nem no disco do servidor. | MinIO em desenvolvimento |
| **Processamento de áudio** | ffmpeg / pydub | Crossfade, normalização de volume e conversão, caso o provedor não aceite troca de idioma inline. | — |
| **Tarefas assíncronas** | `BackgroundTasks` do FastAPI no MVP, depois ARQ + Redis | Gerar áudio leva de segundos a minutos. A API devolve `202 Accepted` e o front acompanha o status. Começar sem fila poupa tempo. | Celery (mais pesado) |
| **Infra** | Docker Compose, GitHub Actions, Vercel (front), Render/Railway (back) | O mesmo ambiente para os 4 integrantes; planos gratuitos ou baratos. | Fly.io |
| **Testes** | pytest, httpx, Vitest | `FakeTTSProvider` e repositórios em memória permitem testar a lógica sem gastar créditos. | — |

## 2. Como as tecnologias se conectam

1. O **navegador** carrega a SPA React (Vite) da Vercel e conversa com a API **FastAPI** por REST/JSON, autenticado com **JWT**. O **TanStack Query** faz as chamadas, mantém o cache e faz o polling do status da geração; o **Zustand** guarda o estado do player.
2. O **FastAPI** expõe o contrato em OpenAPI. Cada requisição passa por Router (Pydantic valida), Service (regras) e Repository (**SQLAlchemy** → **PostgreSQL**). As migrações ficam com o **Alembic**.
3. Ao importar uma história, o **spaCy** e o `wordfreq` anotam trechos (phrasal verbs, palavras difíceis) e o **LLM** traduz esses trechos. O resultado é gravado no PostgreSQL.
4. Ao pedir áudio com um Filtro de Audição, o back-end monta o texto composto (SSML) e chama o **TTS multilíngue** com a mesma `voice_id`. O arquivo vai para o **R2/S3** (`boto3`) e o banco guarda o hash, a URL e a duração.
5. O front recebe **URLs assinadas** e o `HTMLAudioElement` reproduz os segmentos em sequência, pré-carregando o próximo, o que dá a troca de idioma sem corte.
6. O **GitHub Actions** roda testes e publica o front na Vercel e a imagem **Docker** do back-end na Render/Railway.

## 3. Risco tecnológico principal

A qualidade da troca de idioma depende do TTS. Antes de fechar o fornecedor, vale fazer uma **prova de conceito de 1 dia**: sintetizar a mesma frase em português com uma expressão em inglês no meio, via SSML, e avaliar a naturalidade e o custo por caractere. A arquitetura já isola essa decisão atrás da interface `TTSProvider`, então o resultado do teste só altera configuração.
