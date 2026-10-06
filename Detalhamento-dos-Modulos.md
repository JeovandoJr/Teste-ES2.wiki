# Detalhamento dos Módulos

## 1. Funcionalidades por módulo

| Módulo | Funcionalidades | Principais classes |
|---|---|---|
| **auth** | Registrar, autenticar, renovar token, encerrar sessão | `AuthRouter`, `AuthService`, `TokenService`, `PasswordHasher` |
| **users** | Perfil, idioma nativo e idioma-alvo, nível atual (A1–C2) | `UserService`, `UserRepository`, `User` |
| **catalog** | Listar e buscar histórias, detalhar capítulos, expor segmentos anotados, importar e anotar histórias (NLP) | `StoryService`, `StoryRepository`, `Story`, `Segment`, `TextAnnotator` |
| **filters** | Criar, salvar e reutilizar perfis de Filtro de Audição; validar regras | `FilterService`, `ListeningFilter`, `FilterRule` |
| **audio** | Compor frases mistas, sintetizar, cachear, armazenar e servir o áudio; informar status | `AudioGenerationFacade`, `AudioComposer`, `SwapStrategy` (e variantes), `TTSProvider` (e adaptadores) |
| **player** | Salvar e retomar posição, registrar histórico, velocidade preferida | `PlaybackService`, `PlaybackProgress` |
| **assessments** | Teste de nivelamento, quizzes por história, desafios, cálculo e atualização de nível | `PlacementService`, `QuizService`, `LevelCalculator`, `Challenge` |
| **integrations** | Adaptadores de TTS, LLM, NLP e storage | `TTSProvider`, `LLMProvider`, `ObjectStorage` |

## 2. Modelo de dados (relacional)

```mermaid
erDiagram
    USER ||--o{ LISTENING_FILTER : cria
    USER ||--o{ PLAYBACK_PROGRESS : tem
    USER ||--o{ QUIZ_ATTEMPT : realiza
    STORY ||--|{ SEGMENT : "é dividida em"
    STORY ||--o{ QUIZ : possui
    SEGMENT ||--o{ ANNOTATION : contém
    SEGMENT ||--o{ AUDIO_ASSET : "gera (por filtro)"
    LISTENING_FILTER ||--o{ AUDIO_ASSET : "define composição"
    QUIZ ||--o{ QUIZ_ATTEMPT : recebe

    USER {
        uuid id PK
        string email
        string password_hash
        string native_lang
        string target_lang
        string level
    }
    STORY {
        uuid id PK
        string title
        string base_lang
        string level
        string status
    }
    SEGMENT {
        uuid id PK
        uuid story_id FK
        int position
        text text_pt
        text text_en
    }
    ANNOTATION {
        uuid id PK
        uuid segment_id FK
        string kind "phrasal_verb, hard_word, advanced"
        string cefr_level
        int start_char
        int end_char
        string translation
    }
    LISTENING_FILTER {
        uuid id PK
        uuid user_id FK
        string base_lang
        jsonb rules "tipos de trecho e densidade"
        string voice_id
    }
    AUDIO_ASSET {
        uuid id PK
        uuid segment_id FK
        string cache_key "hash(texto composto+voz+lingua)"
        string storage_url
        int duration_ms
        string status
    }
    PLAYBACK_PROGRESS {
        uuid id PK
        uuid user_id FK
        uuid story_id FK
        int position_ms
        float speed
    }
    QUIZ {
        uuid id PK
        uuid story_id FK
        jsonb questions
    }
    QUIZ_ATTEMPT {
        uuid id PK
        uuid user_id FK
        uuid quiz_id FK
        float score
    }
```

## 3. Módulo `audio` (crítico): diagrama de classes

É o módulo que concretiza a proposta. Os **padrões de projeto** estão marcados nas notas.

```mermaid
classDiagram
    direction LR

    class AudioRouter {
        +request_audio(story_id, filter_id)
        +get_status(story_id)
        +get_segment_audio(segment_id)
    }

    class AudioGenerationFacade {
        -composer: AudioComposer
        -tts: TTSProvider
        -storage: ObjectStorage
        -assets: AudioAssetRepository
        +generate(story_id, filter_id) None
        +get_segment_audio(segment_id, filter_id) AudioAsset
    }

    class AudioComposer {
        -factory: SwapStrategyFactory
        +compose(segment, filter) ComposedText
    }

    class SwapStrategy {
        <<interface>>
        +select(annotations, rule) list~Annotation~
    }
    class PhrasalVerbStrategy
    class HardWordStrategy
    class AdvancedVocabStrategy

    class SwapStrategyFactory {
        +create(kind: str) SwapStrategy
    }

    class TTSProvider {
        <<interface>>
        +synthesize(ssml_or_text, voice_id) bytes
        +supports_inline_language() bool
    }
    class AzureTTSAdapter
    class OpenAITTSAdapter
    class ElevenLabsAdapter
    class FakeTTSProvider

    class ObjectStorage {
        <<interface>>
        +put(key, data) url
        +signed_url(key) url
    }
    class S3Storage

    class AudioAssetRepository {
        +find_by_cache_key(key) AudioAsset
        +save(asset)
    }

    class Settings {
        <<Singleton>>
        +get_settings() Settings
    }

    AudioRouter --> AudioGenerationFacade
    AudioGenerationFacade --> AudioComposer
    AudioGenerationFacade --> TTSProvider
    AudioGenerationFacade --> ObjectStorage
    AudioGenerationFacade --> AudioAssetRepository
    AudioComposer --> SwapStrategyFactory
    SwapStrategyFactory ..> SwapStrategy : cria
    SwapStrategy <|.. PhrasalVerbStrategy
    SwapStrategy <|.. HardWordStrategy
    SwapStrategy <|.. AdvancedVocabStrategy
    TTSProvider <|.. AzureTTSAdapter
    TTSProvider <|.. OpenAITTSAdapter
    TTSProvider <|.. ElevenLabsAdapter
    TTSProvider <|.. FakeTTSProvider
    ObjectStorage <|.. S3Storage
    AudioGenerationFacade ..> Settings

    note for AudioGenerationFacade "PADRÃO FACADE: um único método generate() esconde NLP, composição, TTS, upload e persistência. O Router não conhece nenhuma etapa."
    note for SwapStrategy "PADRÃO STRATEGY: cada tipo de filtro (Cenários A, B e C) é uma estratégia intercambiável de seleção de trechos."
    note for SwapStrategyFactory "PADRÃO FACTORY METHOD: escolhe a estratégia a partir da regra do filtro."
    note for TTSProvider "PADRÃO ADAPTER: cada fornecedor com API própria é adaptado à interface única TTSProvider. FakeTTSProvider serve aos testes."
    note for Settings "PADRÃO SINGLETON: configuração única por processo (Pydantic Settings + lru_cache)."
```

### Mapeamento dos cenários da proposta para estratégias

| Cenário | Idioma base | Troca para | Estratégia |
|---|---|---|---|
| A | Português | Phrasal verbs em inglês | `PhrasalVerbStrategy` |
| B | Inglês | Palavras difíceis em português | `HardWordStrategy` (filtra por nível acima do nível do usuário) |
| C | Português | Palavras avançadas em inglês, em quantidade crescente | `AdvancedVocabStrategy` (com densidade progressiva) |

Um filtro pode combinar mais de uma regra (por exemplo, A + C). Nesse caso o `AudioComposer` aplica as estratégias em ordem e resolve sobreposições, mantendo o trecho de maior prioridade.

## 4. Módulo `catalog`: extração e anotação

Padrões **Strategy + Factory Method** também aparecem na entrada de conteúdo (texto digitado, artigo de site ou futuro PDF):

```mermaid
classDiagram
    class ContentExtractor {
        <<interface>>
        +extract(source: str) str
    }
    class RawTextExtractor
    class WebArticleExtractor
    class PdfExtractor

    class ExtractorFactory {
        +create(source: str) ContentExtractor
    }

    class TextAnnotator {
        -nlp_en
        -nlp_pt
        -llm: LLMProvider
        +annotate(segment) list~Annotation~
    }

    class StoryService {
        -factory: ExtractorFactory
        -annotator: TextAnnotator
        -repo: StoryRepository
        +import_story(source) Story
    }

    ContentExtractor <|.. RawTextExtractor
    ContentExtractor <|.. WebArticleExtractor
    ContentExtractor <|.. PdfExtractor
    ExtractorFactory ..> ContentExtractor : cria
    StoryService --> ExtractorFactory
    StoryService --> TextAnnotator

    note for ExtractorFactory "FACTORY METHOD + STRATEGY: novo tipo de fonte = nova classe + uma linha na fábrica."
```

## 5. Diagrama de sequência: gerar e tocar uma história com filtro

```mermaid
sequenceDiagram
    actor U as Usuário
    participant FE as Front-end
    participant R as AudioRouter
    participant F as AudioGenerationFacade
    participant C as AudioComposer
    participant DB as Repository / PostgreSQL
    participant T as TTSProvider (Adapter)
    participant S as ObjectStorage

    U->>FE: Escolhe história e confirma Filtro de Audição
    FE->>R: POST /stories/{id}/audio (filter_id)
    R-->>FE: 202 Accepted (status: generating)
    R->>F: generate(story_id, filter_id) [em background]

    loop para cada segmento (frase)
        F->>C: compose(segment, filter)
        C-->>F: texto composto (SSML com troca de idioma)
        F->>DB: find_by_cache_key(hash)
        alt já existe em cache
            DB-->>F: AudioAsset
        else não existe
            F->>T: synthesize(texto composto, voice_id)
            T-->>F: bytes de áudio
            F->>S: put(key, bytes)
            S-->>F: url
            F->>DB: save(AudioAsset, status=ready)
        end
    end

    loop polling
        FE->>R: GET /stories/{id}/audio/status
        R-->>FE: segmentos prontos
    end
    FE->>U: Inicia reprodução assim que o 1º segmento estiver pronto
```

## 6. Diagrama de atividades: composição de uma frase

```mermaid
flowchart TD
    A([Início: segmento + filtro]) --> B[Carregar anotações do segmento]
    B --> C{Filtro tem regras?}
    C -- não --> H[Usar texto no idioma base]
    C -- sim --> D[Para cada regra: criar estratégia pela fábrica]
    D --> E[Estratégia seleciona trechos a trocar]
    E --> F[Resolver sobreposições e aplicar densidade]
    F --> G[Montar texto com marcação SSML de idioma]
    G --> I[Calcular hash do texto composto + voz]
    H --> I
    I --> J{Áudio em cache?}
    J -- sim --> K[Reutilizar áudio]
    J -- não --> L[Chamar TTSProvider com a mesma voz]
    L --> M{Provedor aceita idioma inline?}
    M -- sim --> N[Uma chamada para a frase inteira]
    M -- não --> O[Sintetizar trechos separados e unir com crossfade]
    N --> P[Salvar no storage e registrar AudioAsset]
    O --> P
    K --> Q([Fim: áudio da frase pronto])
    P --> Q
```

## 7. Módulo `assessments`: nível e desafios

```mermaid
classDiagram
    class PlacementService {
        +start_test(user_id) Test
        +submit(test_id, answers) Level
    }
    class QuizService {
        +get_quiz(story_id) Quiz
        +submit_attempt(user_id, quiz_id, answers) QuizAttempt
    }
    class LevelCalculator {
        +calculate(history) Level
    }
    class Challenge {
        +kind
        +goal
        +is_completed(progress) bool
    }
    class UserService {
        +update_level(user_id, level)
    }

    PlacementService --> LevelCalculator
    QuizService --> LevelCalculator
    QuizService --> Challenge
    LevelCalculator ..> UserService : atualiza nível
```

O nível calculado alimenta o filtro: `HardWordStrategy` e `AdvancedVocabStrategy` consideram "difícil" tudo que está acima do nível atual do usuário. Assim o conteúdo acompanha o aprendizado.

## 8. Padrões de projeto adotados

| # | Padrão | Onde | Motivo |
|---|---|---|---|
| 1 | **Strategy** | `SwapStrategy` (audio), `ContentExtractor` (catalog) | Cenários A, B e C e tipos de fonte são algoritmos intercambiáveis |
| 2 | **Factory Method** | `SwapStrategyFactory`, `ExtractorFactory` | Centraliza a escolha da implementação; adicionar tipo = nova classe |
| 3 | **Facade** | `AudioGenerationFacade` | Esconde o pipeline de 6 etapas atrás de `generate()` |
| 4 | **Adapter** | `AzureTTSAdapter`, `OpenAITTSAdapter`, `ElevenLabsAdapter`, adaptadores de LLM | Troca de fornecedor por configuração e teste com `FakeTTSProvider` |
| 5 | **Repository** | `*Repository` em todos os módulos | Services não dependem do SQLAlchemy; testáveis com repositórios em memória |
| 6 | **Singleton** | `Settings` com `@lru_cache`, clientes HTTP e pool de conexões | Configuração e recursos únicos; no FastAPI o `Depends()` gerencia o ciclo de vida |

Os três primeiros (Strategy, Facade e Adapter) são os centrais do projeto, todos com marcação nos diagramas de classe acima.
