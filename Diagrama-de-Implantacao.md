# Diagrama de Implantação

## 1. Topologia física

```mermaid
flowchart LR
    subgraph CLI[Dispositivo do usuário]
        BR[Navegador web / PWA<br/>React SPA + player de áudio]
    end

    subgraph CDN[Vercel · CDN global]
        FEH[Arquivos estáticos do front-end]
    end

    subgraph PAAS[Render / Railway · contêiner Docker]
        APIC[Contêiner API<br/>FastAPI + Uvicorn<br/>módulos + BackgroundTasks]
    end

    subgraph DBS[Neon / Supabase]
        PG[(PostgreSQL)]
    end

    subgraph OBJS[Cloudflare R2 / Supabase Storage]
        OBJ[(Bucket de áudios<br/>compatível com S3)]
    end

    subgraph EXT[Serviços de terceiros]
        TTS[[API de TTS multilíngue]]
        LLM[[API de LLM]]
    end

    subgraph CI[GitHub]
        GH[Repositório + Actions<br/>build, testes e deploy]
    end

    BR -- "HTTPS: carrega a SPA" --> FEH
    BR -- "HTTPS REST/JSON + JWT" --> APIC
    BR -- "HTTPS: streaming de áudio (URL assinada)" --> OBJ
    APIC -- "TCP/TLS: SQL" --> PG
    APIC -- "API S3: upload e URL assinada" --> OBJ
    APIC -- "HTTPS" --> TTS
    APIC -- "HTTPS" --> LLM
    GH -. "deploy contínuo" .-> FEH
    GH -. "deploy contínuo" .-> APIC
```

> O Mermaid não possui notação UML de implantação nativa. O diagrama acima usa nós (subgrafos) para os ambientes de execução e setas rotuladas para os protocolos, equivalendo a um diagrama de implantação UML simplificado.

## 2. Descrição dos nós

| Nó | Artefatos | Descrição |
|---|---|---|
| **Dispositivo do usuário** | Bundle React/TypeScript | Executa a SPA e reproduz o áudio. Para a troca de idioma, o player só recebe uma sequência de segmentos de áudio já compostos e os toca em ordem, com pré-carga do próximo segmento. |
| **Vercel (CDN)** | Build do front-end (Vite) | Serve arquivos estáticos com baixa latência. Não há renderização no servidor, pois o app é autenticado e não precisa de SEO. |
| **Contêiner da API** | Imagem Docker com FastAPI, módulos e integrações | Único deploy do monolito. Contém o pipeline de geração (NLP, composição e chamadas de TTS), executado em segundo plano. |
| **PostgreSQL gerenciado** | Banco `ouveai` | Usuários, histórias, segmentos, anotações, filtros, cache de áudio, progresso e quizzes. O JSONB guarda as regras de filtro e as perguntas dos quizzes. |
| **Armazenamento de objetos** | Bucket de arquivos MP3/OGG | Guarda os áudios gerados. O cliente recebe URLs assinadas de curta duração e baixa o áudio direto do bucket, sem passar pela API. |
| **TTS e LLM externos** | APIs de terceiros | Chamados apenas pelo back-end, com a chave guardada em variável de ambiente. O front-end nunca vê essas chaves. |
| **GitHub Actions** | Pipelines de CI/CD | Em cada push: lint e testes; na `main`: build da imagem e deploy do front e do back. |

## 3. Como a topologia atende aos requisitos

| Requisito | Decisão de implantação |
|---|---|
| **RNF01** Início rápido | O áudio é entregue direto do armazenamento de objetos por URL assinada, e a geração é feita frase a frase, então a primeira frase toca antes de o resto terminar. |
| **RNF02** Transição sem saltos | A composição acontece no back-end (uma síntese por frase com SSML), e o front só encadeia segmentos prontos com pré-carga. |
| **RNF04** Segurança | HTTPS em todos os enlaces, JWT, hash argon2, chaves de terceiros apenas no servidor, CORS restrito à origem do front-end. |
| **RNF05** Custo de TTS | Cache por hash no banco e no bucket; o mesmo trecho nunca é sintetizado duas vezes. |
| **RNF06** Troca de fornecedor | Provedores configurados por variáveis de ambiente, atrás da interface `TTSProvider`. |
| **RNF07** Ambiente reproduzível | `docker-compose` local (API + PostgreSQL + MinIO como S3 de desenvolvimento) e a mesma imagem em produção. |
| **Escalabilidade** | A API é stateless (JWT, sem sessão em memória), então é possível ter várias réplicas. Se a geração de áudio virar gargalo, ela passa para um worker separado (ARQ + Redis) sem mudar o restante. |

## 4. Ambientes

| Ambiente | Composição |
|---|---|
| **Desenvolvimento** | `docker-compose` com API, PostgreSQL e MinIO; `FakeTTSProvider` para não gastar créditos |
| **Produção** | Vercel + contêiner na Render/Railway + Neon/Supabase + R2, com TTS real |
