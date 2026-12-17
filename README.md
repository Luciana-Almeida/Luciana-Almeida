# Luciana Almeida

[Português](#português) · [English](#english)

## Português

**Soluções de IA para operações jurídicas, da descoberta à produção** · Recife

Me formei em Direito, passei por UX Design e Gestão de Projetos e encontrei na tecnologia o lugar onde tudo isso se junta.

Hoje sou responsável pela área de tecnologia da **Justoo Crédito Judicial Privado** e atuo como PO. Na prática, converso com quem faz o trabalho, descubro onde ele trava e desenvolvo com uma solução para a equipe usar no dia a dia. Foi assim com a triagem de quase 1 milhão de publicações por dia e com a automação dos contratos de cessão.

Também desenhei a plataforma interna da empresa. Ouvi jurídico, comercial, back office e gestão, mapeei as jornadas, prototipei as telas e escrevi as regras de negócio, os requisitos, as permissões e os critérios de aceite. Para o time de desenvolvimento, criei mapas interativos que ligam cada tela à sua regra, e confiro se o que foi construído segue o que foi definido.

Construo com agentes de IA e aprendi muito nesse processo! A minha parte é entender o problema, definir as regras, testar e decidir até onde a IA pode ir. No Direito, um prazo errado custa caro, então prefiro usar IA como uma ferramenta que ajuda a criar soluções, testar e corrigir erros mais rápido e deixar as decisões comigo e meu time de desenvolvimento.

Agora estou me dedicando a programação, junto com as especializações em Deep Learning e Tech Lead, para ir mais fundo no código que coloco em produção.

### O que eu faço

- **Produto de IA:** descoberta com usuários, regras de negócio, requisitos (PRDs), histórias de usuário, critérios de aceite e priorização
- **UX:** mapas de jornada, protótipos de telas, design system e handoff para o desenvolvimento
- **Implantação:** do protótipo à produção, com integração por APIs e acompanhamento do uso
- **Legal Ops:** automação de documentos, contratos, publicações e prazos
- **Qualidade da IA:** avaliação com testes, regras auditáveis e revisão humana

### Projetos em destaque

| Projeto | O que resolve | Como |
|---|---|---|
| [Triagem de decisões no DJEN](https://github.com/Luciana-Almeida/triagem-decisoes-djen) | Encontrar, entre perto de 1 milhão de publicações diárias dos tribunais, os processos no estágio em que a compra do crédito é permitida | Sistema em operação: regras jurídicas auditáveis classificam e TF-IDF com regressão logística ordena a fila, avaliados em teste separado e revisão humana cega. Substituiu a API paga de um fornecedor. Próximo passo: ajuste fino do BERTimbau |
| [Intimações do DJEN por e-mail](https://github.com/Luciana-Almeida/djen-intimacoes) (código aberto) | Acompanhar todo dia as intimações de um número de OAB, com os prazos mais próximos primeiro | O Gemini lê cada publicação e o código calcula o prazo pelas regras do CPC; na dúvida, a intimação vai para conferência humana. Entrega por e-mail, Google Docs e Planilhas, com Google Apps Script e um proxy no Cloud Run. Com testes e guia de instalação |
| [Automação de documentos e contratos de cessão](https://github.com/Luciana-Almeida/automacao-cessao-credito) (estudo de caso, código privado) | Coletar dados e documentos dos clientes e gerar os contratos de cessão de crédito sem retrabalho manual | Painel do negociador, portal do cliente e geração de contrato e declaração em PDF, com Google Apps Script, API do sistema de gestão, Docs e Drive. O fluxo virou referência para o time de desenvolvimento, que o reimplementou na plataforma da empresa |
| [Pauta de audiências do TRT20](https://github.com/Luciana-Almeida/pauta-audiencias-trt20) (código aberto) | Saber quais audiências da semana são de clientes de um escritório trabalhista, sem conferir vara por vara | Varre a pauta pública das 18 unidades de 1º grau e cruza com a lista de clientes. Python puro, sem dependências, com autoteste |
| [Roadmap de Deep Learning](https://github.com/Luciana-Almeida/roadmap-deep-learning) | Organizar o estudo de Deep Learning com um mentor de IA | App web com Gemini, tratamento de cota e falhas da API |
| [Tempo do cumprimento de sentença](https://github.com/Luciana-Almeida/tempo-cumprimento-sentenca) | Estimar em quantos meses um cumprimento de sentença encerra | Análise de sobrevivência com dados públicos do CNJ (Painel de Estatísticas e DataJud), cerca de 30 GB processados com DuckDB (em andamento) |

### Formação

- **Especialização em Deep Learning** — CIn/UFPE (em andamento)
- **Especialização em Tech Lead** — CESAR School (em andamento)
- **Direito** — Faculdade Católica Imaculada Conceição do Recife (FICR, antiga Faculdade Marista), 2016

### Ferramentas

Python · pandas · scikit-learn · PyTorch · TensorFlow/Keras · TypeScript · React · Next.js · Supabase · Google Apps Script · APIs REST · Google Cloud Run · DuckDB · Claude Code · Gemini API · Google Colab

### Contato

lucianaemanuellelima@gmail.com

---

## English

**AI solutions for legal operations, from discovery to production** · Recife, Brazil

I graduated in Law, moved through UX Design and Project Management, and found in technology the place where it all comes together.

Today I lead the technology area at **Justoo Crédito Judicial Privado**, a company that buys court-awarded credits, and act as its Product Owner. In practice, I talk to the people doing the work, find out where it gets stuck, and come back with something the team uses every day. That's how the triage of nearly 1 million daily court publications and the contract automation came about.

I also designed the company's internal platform, now in development. I listened to the legal, sales, back office and management teams, mapped their journeys, prototyped the screens, and wrote the business rules, requirements, permissions and acceptance criteria. For the development team, I created interactive maps that link each screen to its rules, and I check that what gets built matches what was defined.

I build with AI agents, and I've learned a lot along the way. My part is understanding the problem, setting the rules, testing, and deciding how far the AI can go. In law, a wrong deadline is expensive, so I measure before I claim and leave the final word to a person.

I'm now focused on programming, alongside my graduate programs in Deep Learning and Tech Leadership, to go deeper into the code I put into production.

### What I do

- **AI product:** user discovery, business rules, requirements (PRDs), user stories, acceptance criteria and prioritization
- **UX:** journey maps, screen prototypes, design system and developer handoff
- **Deployment:** from prototype to production, with API integrations and post-launch follow-up
- **Legal Ops:** document, contract, court notice and deadline automation
- **AI quality:** evaluation with tests, auditable rules and human-in-the-loop review

### Featured projects

| Project | Problem | Approach |
|---|---|---|
| [Court decision triage (DJEN)](https://github.com/Luciana-Almeida/triagem-decisoes-djen) | Find, among nearly 1 million daily court publications, the cases at the stage where buying the credit is allowed | System in production: auditable legal rules classify and TF-IDF with logistic regression ranks the queue, evaluated on a held-out test set and blind human review. Replaced a vendor's paid API. Next step: fine-tuning BERTimbau |
| [DJEN court notices by email](https://github.com/Luciana-Almeida/djen-intimacoes) (open source) | Track the court notices issued to a lawyer's bar number every day, with the nearest deadlines first | Gemini reads each notice and code calculates the deadline under Brazil's civil procedure rules; unclear cases go to human review. Delivered by email, Google Docs and Sheets, built with Google Apps Script and a Cloud Run proxy. Includes tests and a setup guide |
| [Credit assignment documents and contracts automation](https://github.com/Luciana-Almeida/automacao-cessao-credito) (case study, private code) | Collect client data and documents and generate credit assignment contracts without manual rework | Negotiator dashboard, client portal and PDF generation of the contract and declaration, built with Google Apps Script, a case management API, Docs and Drive. The workflow became the reference for the development team, who rebuilt it in the company's platform |
| [Labor court hearing schedule (TRT20)](https://github.com/Luciana-Almeida/pauta-audiencias-trt20) (open source) | Know which of the week's hearings involve a labor law firm's clients, without checking court by court | Scans the public schedule of all 18 first-instance units and matches it against the client list. Plain Python, no dependencies, with a self-test |
| [Deep Learning roadmap](https://github.com/Luciana-Almeida/roadmap-deep-learning) | Organize Deep Learning studies with an AI mentor | Web app with Gemini, handling API quota and failures |
| [Time to close a judgment enforcement](https://github.com/Luciana-Almeida/tempo-cumprimento-sentenca) | Estimate how many months a judgment enforcement takes to close | Survival analysis on public data from Brazil's National Council of Justice (Statistics Panel and DataJud), about 30 GB processed with DuckDB (in progress) |

### Education

- **Graduate specialization in Deep Learning** — CIn/UFPE (in progress)
- **Graduate specialization in Tech Leadership** — CESAR School (in progress)
- **Law degree** — Faculdade Católica Imaculada Conceição do Recife (FICR, formerly Faculdade Marista), 2016

### Tools

Python · pandas · scikit-learn · PyTorch · TensorFlow/Keras · TypeScript · React · Next.js · Supabase · Google Apps Script · REST APIs · Google Cloud Run · DuckDB · Claude Code · Gemini API · Google Colab

### Contact

lucianaemanuellelima@gmail.com
