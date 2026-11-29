<p align="center">
  <img src="docs/logo.webp" alt="MemoriZe" width="240">
</p>

<h2 align="center">Estude uma vez. Lembre no dia da prova.</h2>

<p align="center">
  Plataforma de estudos para o <b>ENEM</b> que junta flashcards com repetição espaçada, simulados com questões reais e nota TRI,<br>
  correção de redação por IA nas 5 competências e uma assistente de estudos, a <b>LUMI</b>. No celular ou no computador.
</p>

<p align="center">
  <a href="https://memorizenem.vercel.app"><img src="https://img.shields.io/badge/Acessar_o_MemoriZe-6C47FF?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar o MemoriZe"></a>
  <img src="https://img.shields.io/badge/status-em_produção-22C55E?style=for-the-badge" alt="Em produção">
  <img src="https://img.shields.io/badge/PWA-instalável-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA instalável">
</p>

<p align="center">
  <img src="docs/telas/capa.webp" alt="Dashboard do MemoriZe no computador e a LUMI no celular" width="100%">
</p>

> [!NOTE]
> O MemoriZe é um produto em operação, por isso **o código-fonte é privado**. Este repositório apresenta o projeto: as telas, as funcionalidades, as decisões técnicas e o histórico de desenvolvimento (os commits, sem os arquivos de código).

---

## Sumário

- [O problema e a proposta](#o-problema-e-a-proposta)
- [Tour pelo app](#tour-pelo-app)
  - [Landing page e planos](#1-landing-page-e-planos) · [Início](#2-início) · [Flashcards](#3-flashcards-com-repetição-espaçada) · [Simulados](#4-simulados-do-enem) · [Redação](#5-redação-corrigida-por-ia)
  - [LUMI](#6-lumi-a-assistente-de-estudos) · [Mapas mentais e fluxogramas](#7-mapas-mentais-e-fluxogramas) · [Cronograma e Pomodoro](#8-cronograma-e-pomodoro) · [Fórmulas](#9-fórmulas) · [Modo Áudio](#10-modo-áudio)
  - [Perfil, conquistas e configurações](#11-perfil-conquistas-e-configurações) · [Modo escuro](#12-modo-escuro) · [No celular](#13-no-celular)
- [Stack](#stack) · [Arquitetura](#arquitetura) · [Back-end](#back-end-supabase) · [Segurança](#segurança) · [Qualidade](#qualidade-acessibilidade-e-desempenho)
- [Em números](#em-números) · [Autor](#autor)

---

## O problema e a proposta

Quem estuda para o ENEM costuma **esquecer o que estudou** antes da prova e se perde entre vários apps: um para flashcards, outro para simulados, outro para redação, outro para organizar a rotina.

O MemoriZe junta tudo numa plataforma só e organiza o estudo em três passos:

| 1. Aprender | 2. Revisar na hora certa | 3. Treinar como na prova |
| --- | --- | --- |
| Cronograma da semana, flashcards e mapas mentais gerados pela LUMI a partir do próprio resumo do aluno | A repetição espaçada traz cada card de volta pouco antes de ser esquecido: poucos minutos por dia, sem acumular | Simulados cronometrados com questões reais e nota TRI, e redação corrigida nas 5 competências |

---

## Tour pelo app

### 1. Landing page e planos

Página pública com a proposta, os recursos, os planos (Básico e Premium, mensal ou anual) e as dúvidas frequentes. O pagamento é feito pela Hotmart, com 7 dias de teste grátis.

<img src="docs/telas/d-landing.webp" alt="Landing page do MemoriZe" width="100%">

<details>
<summary><b>Ver mais telas: recursos e planos</b></summary>
<br>
<img src="docs/telas/d-landing-recursos.webp" alt="Seção de recursos da landing" width="100%">
<img src="docs/telas/d-landing-planos.webp" alt="Seção de planos da landing" width="100%">
<img src="docs/telas/d-planos.webp" alt="Tela de planos dentro do app" width="100%">
</details>

### 2. Início

O painel do dia: **meta de revisão** com anel de progresso, **sequência** de dias estudando, cards revisados, nota da última redação, gráfico de **evolução nos simulados**, tarefas do cronograma de hoje, atalho para continuar de onde parou e **contagem regressiva para o ENEM**.

<img src="docs/telas/d-dashboard.webp" alt="Tela inicial com meta do dia, sequência e evolução" width="100%">

<details>
<summary><b>Ver mais telas: notificações e LUMI flutuante</b></summary>
<br>
<img src="docs/telas/d-notificacoes.webp" alt="Central de notificações agrupada por dia" width="100%">
<img src="docs/telas/d-lumi-popup.webp" alt="LUMI aberta em popup sobre o Início" width="100%">
</details>

### 3. Flashcards com repetição espaçada

- **Mais de 1.000 cards prontos** em 10 matérias, organizados por matéria e assunto
- O aluno cria os seus **manualmente, importando CSV ou gerando com IA** a partir de um tema
- **Algoritmo SM-2**: depois de ver a resposta, o aluno marca *Errei, Difícil, Bom* ou *Fácil*, e o app calcula quando o card volta
- **Modos de estudo:** clássico, revisão do dia, quiz, resposta digitada (corrigida por IA) e cronometrado
- Cards criados pelo aluno podem ser editados e excluídos; os padrões, não

<img src="docs/telas/d-flash-estudo.webp" alt="Revisão do dia com a resposta e os botões de avaliação" width="100%">

<details>
<summary><b>Ver mais telas: baralhos e criação de cards</b></summary>
<br>
<img src="docs/telas/d-flashcards.webp" alt="Baralhos por matéria com o progresso" width="100%">
<img src="docs/telas/d-flash-novo.webp" alt="Criação de flashcard manual, por CSV ou com IA" width="100%">
</details>

### 4. Simulados do ENEM

- **Questões reais de 2009 a 2023**, com textos, charges e imagens originais
- **Prova completa** de 1º e 2º dia, **simulado rápido** de 15 minutos ou **treino montado** por matéria, ano, dificuldade e quantidade
- Cronômetro, navegação entre questões e simulado salvo para continuar depois
- Resultado com acertos por área e **nota TRI** (Premium); questões erradas ficam guardadas para revisar

<img src="docs/telas/d-simulado-questao.webp" alt="Questão do simulado com cronômetro e alternativas" width="100%">

<details>
<summary><b>Ver mais telas: montar simulado e histórico</b></summary>
<br>
<img src="docs/telas/d-simulados.webp" alt="Tela de simulados com modos, filtros e últimos resultados" width="100%">
</details>

### 5. Redação corrigida por IA

- Temas no estilo ENEM com **textos motivadores**
- Redação **digitada ou fotografada**: a foto passa por **OCR** e vira texto editável
- **Nota de 0 a 1000** com comentário em cada uma das **5 competências**, pontos fortes, pontos a melhorar e o que fazer **para chegar a 1000**
- Histórico com gráfico de evolução, exportação em **PDF**, **dicas por competência** e **redações nota 1000** para estudar a estrutura

<img src="docs/telas/d-redacao-correcao.webp" alt="Correção com nota 960 e comentários por competência" width="100%">

<details>
<summary><b>Ver mais telas: temas, escrita, dicas e nota 1000</b></summary>
<br>
<img src="docs/telas/d-redacao.webp" alt="Temas sugeridos e minhas redações" width="100%">
<img src="docs/telas/d-redacao-escrever.webp" alt="Escrita com textos motivadores ao lado" width="100%">
<img src="docs/telas/d-dicas.webp" alt="Dicas de redação por competência" width="100%">
<img src="docs/telas/d-nota1000.webp" alt="Redações nota 1000 filtradas por ano e tema" width="100%">
</details>

### 6. LUMI, a assistente de estudos

Chat com respostas em tempo real (**streaming**), com fórmulas renderizadas em **KaTeX** e histórico de conversas. A partir de qualquer resposta, o aluno pode **criar flashcards, virar mapa mental ou ouvir um resumo**. A LUMI também abre num popup flutuante em qualquer tela do app.

<img src="docs/telas/d-lumi.webp" alt="Conversa com a LUMI sobre o Modernismo brasileiro" width="100%">

### 7. Mapas mentais e fluxogramas

- **Mapas mentais** gerados pela IA a partir de um resumo ou tema, com visualização em **mapa ou lista**, zoom, arrastar e exportação em **PNG e PDF**
- **Fluxogramas** de processos do ENEM (fotossíntese, ciclo da água, divisão celular...), prontos ou gerados por IA, editáveis e salvos na conta, feitos com **React Flow**

<img src="docs/telas/d-mapa.webp" alt="Mapa mental da Revolução Industrial" width="100%">

<details>
<summary><b>Ver mais telas: fluxogramas</b></summary>
<br>
<img src="docs/telas/d-fluxograma.webp" alt="Fluxograma do processo da fotossíntese" width="100%">
<img src="docs/telas/d-fluxogramas.webp" alt="Fluxogramas salvos e prontos por matéria" width="100%">
</details>

### 8. Cronograma e Pomodoro

- Semana em colunas com os blocos de estudo por horário
- **Gerar com IA**: o aluno informa o objetivo, as matérias e as horas por dia, e a LUMI monta a semana
- **Replanejar com IA** quando há blocos atrasados
- **Pomodoro** integrado (foco e pausa configuráveis), com as sessões contando para as conquistas

<img src="docs/telas/d-cronograma.webp" alt="Cronograma da semana com Pomodoro" width="100%">

<details>
<summary><b>Ver mais telas: gerar cronograma com IA</b></summary>
<br>
<img src="docs/telas/d-cronograma-ia.webp" alt="Diálogo para gerar o cronograma com IA" width="100%">
</details>

### 9. Fórmulas

Mais de **130 fórmulas** de Matemática, Física e Química com busca, filtro por matéria, explicação e botão de copiar.

<img src="docs/telas/d-formulas.webp" alt="Repositório de fórmulas" width="100%">

### 10. Modo Áudio

Resumos narrados por **text-to-speech** para estudar no ônibus ou caminhando. O **player global** continua tocando ao trocar de tela, com velocidade ajustável e avanço de 15 segundos. O aluno também pode gerar áudios de qualquer tema.

<img src="docs/telas/d-audio.webp" alt="Modo Áudio com o player global tocando" width="100%">

### 11. Perfil, conquistas e configurações

- **17 conquistas** em quatro níveis (bronze, prata, ouro e diamante), com progresso de cada uma e aviso animado ao desbloquear
- Uso do plano (correções de redação no mês, mensagens com a LUMI)
- Configurações de tema, notificações no aparelho (push), lembretes inteligentes, sons, troca de senha e **tour guiado** que aparece uma única vez por conta

<img src="docs/telas/d-perfil.webp" alt="Perfil com conquistas e uso do plano" width="100%">

<details>
<summary><b>Ver mais telas: configurações</b></summary>
<br>
<img src="docs/telas/d-config.webp" alt="Configurações de aparência, notificações e conta" width="100%">
</details>

### 12. Modo escuro

Todas as telas têm versão clara e escura, com cores revisadas para manter o contraste.

<img src="docs/telas/claro-escuro.webp" alt="Início no modo claro e no modo escuro" width="100%">

<details>
<summary><b>Ver mais telas no modo escuro</b></summary>
<br>
<img src="docs/telas/d-flash-estudo-dark.webp" alt="Flashcards no modo escuro" width="100%">
<img src="docs/telas/d-redacao-correcao-dark.webp" alt="Correção de redação no modo escuro" width="100%">
<img src="docs/telas/d-simulados-dark.webp" alt="Simulados no modo escuro" width="100%">
</details>

### 13. No celular

Interface pensada primeiro para o celular, com barra de navegação inferior, botão central da LUMI e menu com todas as seções. Pode ser instalado como app (PWA).

<img src="docs/telas/celular-1.webp" alt="Início, flashcards e simulado no celular" width="100%">
<img src="docs/telas/celular-2.webp" alt="Correção da redação, LUMI e mapa mental no celular" width="100%">
<img src="docs/telas/celular-3.webp" alt="Cronograma, Modo Áudio e perfil no celular" width="100%">
<img src="docs/telas/celular-4.webp" alt="Menu, fórmulas e modo escuro no celular" width="100%">

---

## Stack

<p>
  <img src="https://img.shields.io/badge/React_18-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Radix_UI-161618?style=for-the-badge&logo=radixui&logoColor=white" alt="Radix UI">
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Deno-000000?style=for-the-badge&logo=deno&logoColor=white" alt="Deno">
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/ElevenLabs-000000?style=for-the-badge&logo=elevenlabs&logoColor=white" alt="ElevenLabs">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

| Camada | Tecnologias |
| --- | --- |
| **Interface** | React 18, TypeScript, Vite, Tailwind CSS com design tokens próprios (claro e escuro), Radix UI (shadcn/ui), Framer Motion, Lucide |
| **Estado e formulários** | TanStack Query, React Hook Form, Zod |
| **Visualização** | React Flow (fluxogramas), Recharts (evolução), KaTeX + react-markdown (fórmulas e textos da IA), jsPDF (exportação) |
| **Back-end** | Supabase: Postgres, Auth, Storage, Realtime e Edge Functions em Deno |
| **IA** | Google Gemini (correção, OCR, chat, geração de conteúdo) e ElevenLabs (text-to-speech) |
| **Plataforma** | PWA com service worker e Web Push, pagamentos pela Hotmart, deploy na Vercel |
| **Testes** | Bun test |

## Arquitetura

```mermaid
flowchart LR
  subgraph Cliente
    A["App React (PWA)<br/>hospedado na Vercel"]
  end
  subgraph Supabase
    B[("Postgres<br/>32 tabelas com RLS")]
    S["Auth e Storage"]
    C["15 Edge Functions<br/>(Deno)"]
  end
  A -->|"consultas protegidas por RLS"| B
  A --> S
  A -->|"token da sessão"| C
  C --> B
  C --> D["Google Gemini"]
  C --> E["ElevenLabs"]
  F["Hotmart"] -->|"webhook de compra"| C
  C -->|"Web Push"| A
```

## Back-end (Supabase)

### Edge Functions

| Função | O que faz |
| --- | --- |
| `chat-memorize` | Chat da LUMI com respostas em streaming |
| `correct-essay` | Correção da redação nas 5 competências |
| `ocr-essay` | Transforma a foto da redação em texto |
| `evaluate-answer` | Avalia a resposta digitada no modo de flashcards |
| `generate-flashcards` | Gera flashcards a partir de um tema ou texto |
| `generate-mindmap` | Gera mapas mentais |
| `generate-flowchart` | Gera fluxogramas |
| `generate-study-plan` | Monta e replaneja o cronograma da semana |
| `generate-audio-content` | Escreve o roteiro dos resumos em áudio |
| `elevenlabs-tts` | Converte o roteiro em áudio (text-to-speech) |
| `generate-smart-notification` | Cria lembretes personalizados a partir do progresso do aluno |
| `send-push-notification` | Envia notificações push (Web Push) |
| `fetch-enem-questions` | Busca as questões oficiais do ENEM |
| `score-simulado` | Corrige o simulado no servidor e calcula a nota TRI |
| `hotmart-webhook` | Recebe as compras e cancelamentos da Hotmart e atualiza a assinatura |

### Modelo de dados (principais tabelas)

| Área | Tabelas |
| --- | --- |
| Usuário e progresso | `profiles`, `user_progress`, `user_stats`, `subject_progress`, `study_history`, `user_badges` |
| Flashcards | `flashcards`, `flashcard_reviews`, `flashcard_card_stats` |
| Simulados | `simulation_attempts`, `simulation_results`, `wrong_questions` |
| Redação | `essays`, `essay_prompts` |
| LUMI | `lumi_conversations`, `lumi_messages` |
| Conteúdo salvo | `saved_mindmaps`, `saved_flowcharts`, `user_audio` |
| Rotina | `study_blocks`, `tasks`, `pomodoro_sessions` |
| Notificações | `notifications`, `push_subscriptions` |
| Planos | `subscriptions`, `plan_offers`, `hotmart_events`, `usage_events` |

## Segurança

- **Row Level Security ativo nas 32 tabelas**: cada aluno só lê e altera os próprios dados
- As chaves das APIs de IA ficam **só nas Edge Functions**, que exigem o token da sessão do usuário
- A nota do simulado é **calculada no servidor**, e não no navegador
- O webhook da Hotmart é validado antes de liberar qualquer plano; **o Premium nunca é liberado por padrão**
- Exclusão de flashcards filtrada pelo id do card **e** pelo dono, para nunca apagar cards padrão ou de outro aluno
- Links de notificação restritos a rotas internas do app
- Mudanças no banco feitas por 22 migrations versionadas

## Qualidade, acessibilidade e desempenho

- **66 testes automatizados** cobrindo a lógica de negócio: SM-2, blocos do cronograma, Pomodoro, leitura da correção de redação, conquistas, notificações e regras de exclusão
- **Acessibilidade:** navegação por teclado, foco visível, `aria-live` nos avisos, rótulos em todos os controles e alvos de toque de 44 px
- **Responsivo:** telas conferidas em 360, 390 e 1440 px, claro e escuro, sem rolagem lateral
- **Desempenho e SEO:** imagens em WebP, cache de áudio, Open Graph para compartilhamento e PWA instalável

## Em números

| 24 telas | 15 Edge Functions | 32 tabelas com RLS | 22 migrations | 66 testes | 750+ commits |
| :-: | :-: | :-: | :-: | :-: | :-: |

## Autor

**Guilherme Rocha**, estudante de Análise e Desenvolvimento de Sistemas na FIAP. Idealizei e desenvolvi o MemoriZe: produto, interface, banco de dados, integrações com IA e pagamentos.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/guilherme-rocha-tech)
[![Portfólio](https://img.shields.io/badge/Portfólio-6C47FF?style=for-the-badge&logo=vercel&logoColor=white)](https://guilhermerochadev-zeta.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rochagx)

---

<sub>© Guilherme Rocha. Todos os direitos reservados. O código-fonte é privado, e as imagens e textos deste repositório não podem ser reutilizados sem autorização.</sub>
