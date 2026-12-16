# Luciana Almeida

[Português](#português) · [English](#english)

## Português

**Dados e IA aplicados ao Direito** · Recife

Sou formada em Direito, passei por UX Design e Gestão de Projetos e hoje construo soluções de dados e IA para problemas jurídicos reais. Entendo o processo judicial por dentro e sei transformar essa leitura em código, modelo e produto que outra pessoa consegue usar.

Na **Justoo Crédito Judicial Privado**, sou responsável pela área de tecnologia e atuo como PO: criei as regras de negócio da operação de compra de créditos judiciais desde o início. Além de definir o produto, construo sozinha automações, análises de dados e ferramentas com IA, com desenvolvimento assistido por IA e Google Workspace.

### Como trabalho

- **De ponta a ponta:** do entendimento jurídico do problema ao dado, ao modelo e à ferramenta que a equipe usa no dia a dia, sem repasses entre áreas.
- **Com agentes de IA:** uso Claude Code e skills próprias para planejar, implementar, testar e revisar. Os agentes multiplicam a execução e eu cuido da direção e da qualidade.
- **Medindo antes de afirmar:** comparo cada solução com uma linha de base ou um gabarito separado antes de dizer que ela funciona.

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

Python · pandas · scikit-learn · PyTorch · TensorFlow/Keras · TypeScript · React · Next.js · Supabase · Google Apps Script · Gemini API · Google Colab

### Contato

lucianaemanuellelima@gmail.com

---

## English

**Data and AI for Law** · Recife, Brazil

I hold a law degree, moved through UX Design and Project Management, and now build data and AI solutions for real legal problems. I understand how court cases work from the inside and turn that knowledge into code, models and products other people can use.

At **Justoo Crédito Judicial Privado**, a company that buys court-awarded credits, I'm responsible for the technology area and act as Product Owner: I have designed the business rules of its operation since the beginning. Beyond defining the product, I build automations, data analyses and AI tools on my own, using AI-assisted development and Google Workspace.

### How I work

- **End to end:** from understanding the legal problem to the data, the model and the tool the team uses every day, with no hand-offs between departments.
- **With AI agents:** I use Claude Code and my own skills to plan, implement, test and review. The agents multiply execution; I own direction and quality.
- **Measuring before claiming:** I compare every solution against a baseline or a held-out gold set before saying it works.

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

Python · pandas · scikit-learn · PyTorch · TensorFlow/Keras · TypeScript · React · Next.js · Supabase · Google Apps Script · Gemini API · Google Colab

### Contact

lucianaemanuellelima@gmail.com
