<p align="center">
  <img src="docs/prints/logo.webp" alt="MemoriZe" width="220">
</p>

<h3 align="center">Estude uma vez. Lembre no dia da prova.</h3>

<p align="center">
  Plataforma de estudos para o ENEM com flashcards de repetição espaçada, simulados com questões reais,<br>
  correção de redação por IA e uma assistente de estudos, no celular ou no computador.
</p>

<p align="center">
  <a href="https://memorizenem.vercel.app"><img src="https://img.shields.io/badge/Acessar_o_MemoriZe-6C47FF?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar o MemoriZe"></a>
</p>

<p align="center">
  <img src="docs/prints/hero-dashboard.webp" alt="Tela inicial do MemoriZe no celular e a LUMI explicando o Teorema de Pitágoras" width="560">
</p>

> **Sobre este repositório:** o MemoriZe é um produto em operação, então o código-fonte é privado. Aqui ficam a apresentação do projeto, as telas, as decisões técnicas e o histórico de desenvolvimento (os commits, sem os arquivos de código).

---

## O que o MemoriZe faz

| | Funcionalidade | Como funciona |
| :-: | --- | --- |
| 🃏 | **Flashcards com repetição espaçada** | Mais de 1.000 cards prontos em 10 matérias, ou criados pelo aluno (manual, CSV ou com IA). O algoritmo **SM-2** decide quando cada card volta. Modos clássico, revisão, quiz, resposta digitada e cronometrado |
| 📝 | **Simulados do ENEM** | Questões reais de 2009 a 2023, prova completa de 1º e 2º dia, simulado rápido ou treino por matéria, ano e dificuldade, com cronômetro e **nota no modelo TRI** |
| ✍️ | **Correção de redação por IA** | Tema com textos motivadores, redação digitada ou fotografada (**OCR**) e nota com comentário em cada uma das **5 competências** do ENEM, além de dicas e redações nota 1000 |
| 🤖 | **LUMI, a assistente de estudos** | Chat que explica conteúdos com fórmulas (**KaTeX**) e transforma a resposta em flashcards, mapa mental ou áudio. Também fica num popup flutuante em qualquer tela |
| 🧠 | **Mapas mentais e fluxogramas** | Gerados por IA a partir de um resumo ou tema, com visualização em mapa ou lista, zoom e exportação em PNG e PDF |
| 📅 | **Cronograma e Pomodoro** | Plano da semana montado com IA, tarefas por horário e foco em blocos de 25 minutos |
| 🎧 | **Modo Áudio** | Resumos narrados (**text-to-speech**) com player global, que continua tocando ao trocar de tela, e velocidade ajustável |
| 🏆 | **Conquistas, sequência e notificações** | Medalhas por nível, dias seguidos de estudo, notificações no app e **push** (PWA) |

## Telas

<table>
  <tr>
    <td align="center"><img src="docs/prints/print-flashcards.webp" width="230" alt="Flashcard com resposta e botões de revisão"><br><sub>Flashcards com SM-2</sub></td>
    <td align="center"><img src="docs/prints/print-simulado.webp" width="230" alt="Simulado com cronômetro"><br><sub>Simulado com cronômetro</sub></td>
    <td align="center"><img src="docs/prints/print-redacao.webp" width="230" alt="Correção de redação com nota 960"><br><sub>Correção da redação</sub></td>
    <td align="center"><img src="docs/prints/print-lumi.webp" width="230" alt="Conversa com a LUMI"><br><sub>LUMI</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="center"><img src="docs/prints/print-mapa-mental.webp" width="260" alt="Mapa mental"><br><sub>Mapa mental</sub></td>
    <td align="center"><img src="docs/prints/print-fluxograma.webp" width="260" alt="Fluxograma"><br><sub>Fluxograma</sub></td>
    <td align="center"><img src="docs/prints/print-cronograma.webp" width="260" alt="Cronograma e Pomodoro"><br><sub>Cronograma e Pomodoro</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/prints/print-modo-audio.webp" width="260" alt="Player do Modo Áudio"><br><sub>Modo Áudio</sub></td>
    <td align="center"><img src="docs/prints/print-conquistas.webp" width="260" alt="Conquistas"><br><sub>Conquistas</sub></td>
    <td align="center"><img src="docs/prints/print-notificacoes.webp" width="260" alt="Central de notificações"><br><sub>Notificações</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/prints/dashboard-desktop.png" alt="Dashboard no computador" width="820"><br>
  <sub>Dashboard no computador</sub>
</p>

## Stack

<p>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Deno-000000?style=for-the-badge&logo=deno&logoColor=white" alt="Deno">
  <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

| Camada | Tecnologias |
| --- | --- |
| **Front-end** | React 18, TypeScript, Vite, Tailwind CSS, Radix UI (shadcn/ui), TanStack Query, React Router, React Hook Form + Zod |
| **Visualização** | React Flow (fluxogramas), Recharts (gráficos de evolução), KaTeX (fórmulas), jsPDF (exportação) |
| **Back-end** | Supabase: Postgres com **Row Level Security** nas 32 tabelas, Auth, Storage e **15 Edge Functions** em Deno |
| **IA** | Google Gemini para correção de redação, OCR, chat, geração de flashcards, mapas, fluxogramas, plano de estudos e notificações; text-to-speech para o Modo Áudio |
| **Plataforma** | PWA instalável com notificações push, pagamentos via Hotmart (webhook) e deploy na Vercel |

## Arquitetura

```mermaid
flowchart LR
  A["App React (PWA)<br/>Vercel"] -->|"Auth + consultas com RLS"| B[("Supabase<br/>Postgres")]
  A -->|"token da sessão"| C["Edge Functions<br/>(Deno)"]
  C --> D["Gemini<br/>correção, OCR, chat, geração"]
  C --> E["Text-to-speech<br/>Modo Áudio"]
  C --> B
  F["Hotmart"] -->|"webhook"| C
  C -->|"push"| A
```

## Decisões técnicas

- **Repetição espaçada (SM-2):** cada resposta (Errei, Difícil, Bom, Fácil) recalcula o intervalo e a facilidade do card. As revisões ficam no banco por usuário.
- **Nota TRI nos simulados:** a pontuação segue o modelo da prova, e não só a contagem de acertos.
- **Segurança:** RLS em todas as tabelas; as chaves das APIs de IA só existem nas Edge Functions, que exigem o token da sessão do usuário; os cards criados pelo aluno só podem ser editados ou excluídos pelo próprio dono.
- **Planos:** a liberação de recursos vem do webhook da Hotmart. O plano Premium nunca é liberado por padrão.
- **Qualidade:** a lógica de negócio (SM-2, blocos do cronograma, Pomodoro, parsing da correção de redação, conquistas, notificações) tem **66 testes automatizados**, e as mudanças no banco são feitas por **22 migrations** versionadas.
- **Acessibilidade e mobile:** navegação por teclado, foco visível, `aria` nos componentes interativos, modo claro e escuro, e telas testadas em 360, 390 e 1440 px.

## Em números

| 24 telas | 15 Edge Functions | 22 migrations | 66 testes | 750+ commits |
| :-: | :-: | :-: | :-: | :-: |

## Autor

**Guilherme Rocha**, estudante de Análise e Desenvolvimento de Sistemas na FIAP.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/guilherme-rocha-tech)
[![Portfólio](https://img.shields.io/badge/Portfólio-6C47FF?style=for-the-badge&logo=vercel&logoColor=white)](https://guilhermerochadev-zeta.vercel.app)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Rochagx)

---

<sub>© Guilherme Rocha. Todos os direitos reservados. As imagens e textos deste repositório não podem ser reutilizados sem autorização.</sub>
