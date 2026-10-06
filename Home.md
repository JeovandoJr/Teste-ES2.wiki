# Ouve.AI — Definição Arquitetural

Plataforma de streaming de áudio no estilo podcast, voltada ao aprendizado de idiomas. O diferencial é o **Filtro de Audição**: o usuário define, antes de ouvir, quais trechos da história (phrasal verbs, palavras difíceis, vocabulário avançado) serão narrados no outro idioma, **com a mesma voz** do narrador e sem cortes perceptíveis.

## Navegação

| Página | Conteúdo |
|---|---|
| [Visão Geral](Visao-Geral) | Organização top-down, módulos, regras de comunicação, bibliotecas e sistemas externos, padrão arquitetural |
| [Detalhamento dos Módulos](Detalhamento-dos-Modulos) | Funcionalidades por módulo, diagramas de classe, sequência e atividades, padrões de projeto |
| [Diagrama de Implantação](Diagrama-de-Implantacao) | Topologia física e atendimento aos requisitos não funcionais |
| [Definição Tecnológica](Definicao-Tecnologica) | Linguagens, frameworks, banco, serviços e justificativas |

## Resumo das decisões

- **Arquitetura:** monolito modular em camadas (Router → Service → Repository), com módulos isolados e uma camada de integrações externas.
- **Padrões de projeto:** Strategy, Factory Method, Facade, Adapter, Repository e Singleton (os três primeiros são os centrais).
- **Núcleo do sistema:** o pipeline NLP → seleção de trechos pelo filtro → TTS multilíngue com voz única → cache e streaming.
- **Implantação:** SPA na Vercel, API em contêiner (Render/Railway), PostgreSQL gerenciado, áudio em armazenamento de objetos compatível com S3.

## Requisitos (base para a arquitetura)

**Funcionais**

- RF01 Cadastro, login e perfil do usuário.
- RF02 Catálogo de histórias com busca e filtro por nível.
- RF03 Painel de Filtro de Audição: idioma principal, tipo de trecho a trocar (phrasal verbs, palavras difíceis, vocabulário avançado) e densidade.
- RF04 Reprodução com pausa, avanço/retorno de 15 s e velocidade.
- RF05 Mistura de idiomas na mesma faixa, com a mesma voz.
- RF06 Teste de nivelamento e cálculo de nível do usuário.
- RF07 Quizzes e desafios por história, com progresso e histórico.
- RF08 Salvar e reutilizar perfis de filtro.

**Não funcionais**

- RNF01 Início da reprodução em até 3 s para conteúdo já em cache. Para conteúdo novo, gerar a primeira frase e tocar enquanto as demais são geradas (streaming por segmento).
- RNF02 Transições de idioma sem silêncio ou salto perceptível (crossfade de até 80 ms ou síntese única com SSML).
- RNF03 Mesma identidade de voz nos dois idiomas.
- RNF04 Senhas com hash (argon2), tokens JWT de curta duração, HTTPS.
- RNF05 Custo de TTS controlado por cache e reuso de segmentos.
- RNF06 Troca de provedor de TTS/LLM sem alterar regras de negócio.
- RNF07 Ambiente reproduzível (Docker) para toda a equipe.

## Limitações conhecidas

- O custo do TTS multilíngue é o maior do projeto.
- Histórias de terceiros podem ter implicações de direitos autorais; no escopo atual o catálogo usa conteúdo próprio ou de domínio público.
- A qualidade da troca de idioma depende do provedor de TTS escolhido.
