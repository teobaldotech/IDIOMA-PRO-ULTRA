# LingoMaster PRO ULTRA B1/B2

Plataforma web interativa de **inglês intermediário e profissional (CEFR B1/B2)** voltada ao vocabulário de tecnologia, ambiente corporativo, entrevistas técnicas, code reviews e retenção com flashcards 3D e áudio nativo.

Desenvolvida como aplicação *single-file* em **HTML5, Tailwind CSS e JavaScript (ES6+)**, com foco em responsividade *mobile-first* para Android e desktop, *dark mode* e persistência local no navegador.

---

## Principais Funcionalidades

### 1. Dashboard & Gamificação Persistente (`localStorage`)
* **Sistema de XP e Níveis CEFR:** acumula pontos ao responder questões de gramática, concluir diálogos e marcar flashcards como dominados, evoluindo dinamicamente entre **B1 Intermediate**, **B1+ Advancing**, **B2 Upper-Int.** e **B2+ Mastery**.
* **Sequência Diária (Streak):** controla dias consecutivos de estudo com base na data de acesso.
* **Persistência Automática:** salva XP, sequência, cards dominados e preferência de tema (`dark` / `light`) via `localStorage` (`lingomaster_pro_state_v2`).

### 2. Glossário Tech & Business
* Busca instantânea por termo, definição ou frase de exemplo.
* Filtros por categoria: **Todos**, **Tech & Dev**, **Corporate & Agile** e **Idiomas Work**.
* Pronúncia em inglês via `speechSynthesis` (`en-US` / `en-GB`), transcrição fonética IPA e frases contextualizadas com tradução em português.

### 3. Grammar & Structure Master (10 Questões B1/B2)
* Questões cobrindo *Conditionals*, *Present Perfect Continuous*, *Passive Voice*, *Modal Verbs of Deduction*, *Connectors*, *Gerund vs. Infinitive*, *Reported Speech*, *Relative Clauses*, *Tech Collocations* e *Unless*.
* Feedback imediato com explicação gramatical e leitura em áudio da pergunta.

### 4. Simulador de Diálogos Profissionais (4 Cenários)
* **Tech Job Interview:** entrevista técnica e apresentação de experiência.
* **Daily Agile Stand-up:** alinhamento diário, entregas e bloqueios.
* **PR & Code Review:** discussão técnica colaborativa com Tech Lead.
* **Salary Negotiation:** negociação salarial e contraproposta profissional.
* Dicas contextuais nas respostas adequadas e orientação corretiva nas escolhas inadequadas.

### 5. Flashcards 3D com SRS, Shuffle e Atalhos
* Animação de giro 3D (`perspective-1000`, `transform-style-3d`, `backface-visibility: hidden`).
* Áudio em velocidade normal (`0.92x`), lenta (`0.65x`) e leitura da frase de exemplo.
* Filtro por categoria e modo **Apenas Não Dominados**, embaralhamento (`Shuffle`) e marcação de **Dominado (+10 XP)**.
* **Atalhos de teclado** na aba de flashcards:
  * `Espaço` — virar o card
  * `→` / `←` — próximo / card anterior
  * `R` — ouvir pronúncia do termo

---

## Tecnologias Utilizadas

* **HTML5** (estrutura semântica e aplicação de arquivo único)
* **Tailwind CSS** (estilização utilitária e *dark mode* por classe)
* **JavaScript (ES6+)** (gerenciamento de estado, DOM dinâmico, `localStorage` e Web Speech API)
* **Font Awesome 6** & **Google Fonts (`Inter`)**

---

## Como Executar

1. Faça o download ou clone o arquivo `index.html` do repositório.
2. Abra o arquivo diretamente em qualquer navegador moderno (Google Chrome no Android ou desktop).
3. Não exige servidor backend, banco de dados ou instalação de dependências.

---

## Autor

**Teobaldo Machado Batista Ribeiro**  
Graduado em Tecnologia em Redes de Computadores — Estácio Fase (Sergipe)  
Aracaju, Sergipe — Brasil  
GitHub: [github.com/teobaldotech](https://github.com/teobaldotech)
