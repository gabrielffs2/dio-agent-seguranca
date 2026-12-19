# 🤖 DIO Agent

> Seu mentor de Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar com mais clareza, destravar desafios e entender qualquer conceito.

> 🛡️ **Especialização em Segurança:** nesta versão, o DIO Agent ganhou uma skill de **Análise de Vulnerabilidades**. Além de mentor de estudos, ele agora ajuda a entender falhas de segurança, avaliar riscos e aplicar boas práticas defensivas, sempre em ambiente de estudo ou autorizado.

E você não precisa instalar nada complicado. Em **3 passos simples**, o seu mentor de IA estará pronto para usar.

---

## ✨ Antes de começar: dois conceitos rápidos

Para usar o DIO Agent, basta entender duas palavras. As duas estão no [Glossário completo](docs/glossary.md), mas aqui vai a versão rápida:

- 🧠 **Agente de IA:** um chatbot comum responde perguntas, como um buscador mais esperto. Um *agente* de IA vai além: ele lê, planeja e executa passos para te ajudar a alcançar um objetivo. É a diferença entre alguém que te explica o caminho e alguém que caminha junto com você. O DIO Agent é um agente desse tipo: um tutor particular que acompanha a sua evolução.

- 🖥️ **Harness:** é o programa onde a conversa com o agente acontece. Vale a comparação: o agente é o professor, e o harness é a sala de aula. O mesmo professor pode dar aula em salas diferentes. Por isso o DIO Agent funciona em qualquer harness: você escolhe a "sala" no Passo 1, e o seu mentor continua o mesmo.

Pronto. Com isso já dá para começar.

---

## 🎯 O que o DIO Agent faz por você

| Você precisa de... | O DIO Agent... |
|--------------------|----------------|
| Saber por onde começar | Monta um plano de estudos no seu ritmo |
| Destravar um desafio | Te guia até a solução, sem entregar a resposta pronta |
| Entender um conceito | Explica de forma simples, com analogias e exemplos |
| Tirar uma dúvida atual | Pesquisa na web e fundamenta a resposta com fontes |
| Preparar o portfólio para uma vaga | Revisa seu GitHub com olhar de recrutador e sugere melhorias |
| Entender uma vulnerabilidade ou falha de segurança | Explica o conceito, avalia o risco e recomenda correções e boas práticas defensivas |

Ele conhece os formatos da DIO: Bootcamps, Formações, Acelerações, Cursos, English4Tech, Desafios de Código, Desafios de Projeto, Desafios Criativos, Lives e Mentorias. Assim, as recomendações sempre apontam para algo que você já tem na plataforma.

---

## 🚀 Comece em 3 passos

### 1️⃣ Instale um Harness

O harness é o programa que dá vida ao agente. Recomendamos o **Google Antigravity**, que tem limites de uso mais generosos para quem está começando. Mas qualquer harness moderno funciona.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

Escolha um e siga o passo a passo da documentação oficial dele. Cada documentação já traz tudo certinho para o seu sistema, então a instalação é tranquila.

### 2️⃣ Configure o DIO Agent

Agora você vai baixar este repositório para o seu computador. Escolha a forma mais simples para você:

**Opção A: com Git** (se você já usa Git)

```bash
git clone https://github.com/digitalinnovationone/dio-agent.git
```

**Opção B: baixando o .zip** (se você não usa Git)

Na página do repositório no GitHub, clique no botão verde **Code** e depois em **Download ZIP**. Em seguida, extraia a pasta em um lugar fácil de encontrar.

Com o repositório baixado, abra a pasta `dio-agent` no harness que você instalou. Cada harness tem o seu jeito de abrir uma pasta de projeto, e a documentação dele mostra como fazer isso.

E é só isso! O harness lê automaticamente o arquivo `AGENTS.md` e o agente já sabe quem é: o seu mentor de estudos da DIO.

> 🔒 **Sua memória fica só com você.** O agente guarda seu perfil em `agent/memory/student.md`, que está no `.gitignore` e nunca vai para o GitHub. Se o arquivo não existir (por exemplo, depois de clonar o repositório), copie `agent/memory/student.example.md` para `student.md` e preencha com seus dados. O agente atualiza essa memória conforme você conversa.

> 🔄 **Fique de olho nas atualizações.** Não importa se você usou o Git ou o .zip: o repositório do DIO Agent evolui com o tempo. De tempos em tempos, vale voltar aqui e pegar a versão mais recente. Quem usou Git pode rodar `git pull` (ou pedir pro próprio DIO Agent rodar); quem baixou o .zip pode baixar de novo. Assim o seu mentor está sempre com o melhor que a gente tem a oferecer.

### 3️⃣ Hands On!

Agora é só conversar. Você pode falar naturalmente, com as suas palavras. Mas, principalmente nas primeiras vezes, vale usar um modelo de prompt pronto: é só copiar e preencher os campos entre colchetes. Quanto mais contexto você dá, melhor o agente ajuda.

**🗺️ Plano de estudos**

```
Quero montar um plano de estudos (se possível, com materiais complementares).
- Meu objetivo: [ex: aprender mais sobre IA, ser dev back-end, concluir um bootcamp]
- Experiência ou carreira da DIO: [URL ou nome do bootcamp/formação, ou de uma carreira da DIO]
- Meu nível hoje: [iniciante, intermediário, avançado]
- Tempo disponível: [ex: 1 hora por dia, de segunda a sexta]
```

**🔓 Destravar desafio**

```
Estou travado em um Desafio de [Código, Projeto ou Criativo] da DIO.
- O que o desafio pede: [cole o enunciado ou descreva]
- Onde eu travei: [explique o ponto da dificuldade]
- Meu código atual: [cole aqui, se for Desafio de Código]
- Link do repositório base: [cole aqui, se for Desafio de Projeto]
Me ajuda a destravar sem dar a resposta pronta.
```

**💡 Explicar conceito**

```
Me explica o conceito de [ex: API, laço de repetição, herança].
- Meu nível: [nunca vi, já ouvi falar, quero aprofundar]
- Onde apareceu: [ex: no curso X de um bootcamp] (opcional)
```

**🧭 Caminho AI Builder**

```
Quero escolher meu próximo passo na Carreira AI Builder.
- O que quero construir com IA: [ex: um produto para o meu negócio, um software, agentes que automatizam processos, ainda não sei]
- Minha experiência com programação: [nenhuma, o básico, trabalho com desenvolvimento]
- Meu objetivo: [ex: mudar de carreira, tirar uma ideia do papel]
```

**🔎 Pesquisa na web**

```
Preciso de uma informação atual: [ex: versão estável do Node, lançamento de uma ferramenta].
- Por que preciso: [ex: decidir qual tecnologia usar no projeto]
- O que eu já sei ou encontrei: [opcional]
```

**💼 Revisão de portfólio**

```
Revisa meu portfólio antes de eu aplicar para [vaga/empresa].
- Vaga alvo: [nível e stack, se souber]
- Projetos para revisar: [links do GitHub, de 2 a 3]
- O que mais me preocupa: [ex: README, código, mensagens de commit, deploy]
```

**🛡️ Análise de vulnerabilidades**

```
Quero analisar uma vulnerabilidade.
- Cenário: [ex: trecho de código, servidor de laboratório, configuração]
- O que eu observei: [descreva o comportamento ou cole o trecho]
- Meu nível em segurança: [iniciante, intermediário, avançado]
```

Não precisa de comando especial nem de formato perfeito: o agente conduz a conversa a partir daí e pede mais detalhes se precisar.

---

## 🧩 As skills do agente

Uma **skill** é uma habilidade do agente, descrita em um guia passo a passo. O DIO Agent vem com sete:

| Skill | Para que serve |
|-------|----------------|
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma didática, com analogias e exemplos |
| [Pesquisa na web](skills/web-search/SKILL.md) | Fundamenta respostas com informação atual e fontes citadas |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Revisa GitHub e portfólio com olhar de recrutador técnico |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder |
| [Análise de vulnerabilidades](skills/vulnerability-analysis/SKILL.md) | Ensina a analisar vulnerabilidades, riscos e boas práticas defensivas |

Você não precisa "chamar" uma skill. O agente percebe o que você precisa e usa a skill certa sozinho.

---

## 🔐 Especialização em Segurança

A especialização transforma o DIO Agent em um mentor que também acompanha estudos de **Segurança da Informação**, com foco em **análise defensiva**. Ela é construída em torno da skill de análise de vulnerabilidades, que ensina o estudante a entender o cenário antes de propor qualquer correção.

### O que foi adicionado

- **`skills/vulnerability-analysis/SKILL.md`** — nova skill com `name` e `description`, processo de análise em 6 etapas (entender o cenário, explicar o conceito, analisar o risco, mostrar como profissionais investigam, recomendar melhorias e verificar o aprendizado) e regras de conduta defensiva.
- **`skills/vulnerability-analysis/README.md`** — visão geral da skill: objetivo, quando usar, limite e fluxo.
- **`agent/knowledge/security-basics.md`** — base de conhecimento com vulnerabilidade, ameaça, risco, os princípios de segurança (confidencialidade, integridade e disponibilidade) e boas práticas.
- **`agent/persona.md`** — nova seção **Especialização em Segurança**, orientando o agente a manter a postura de mentor, fazer perguntas antes de responder e priorizar boas práticas defensivas.
- **`AGENTS.md`** — skill registrada na tabela **Skills** e reforçada na seção **Security Skills**.
- **`agent/App.py`** — exemplo de função de login usado no teste de análise e correção de SQL injection.
- **`prints/`** — prints finais do teste do código, dos arquivos da especialização e do teste da skill no Hermes.

### Melhoria de segurança aplicada no `agent/App.py`

O exemplo de login tinha uma consulta SQL montada com f-string:

```python
query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"
cursor.execute(query)
```

Isso permite **SQL injection** quando os campos vêm de uma interface: o atacante consegue alterar a lógica da consulta e, em certas condições, contornar a autenticação. No teste, o Hermes identificou a falha, explicou o risco e citou a técnica **T1190 — Exploit Public-Facing Application** do MITRE ATT&CK.

A versão corrigida passou a usar **consulta parametrizada** com placeholders `?` e **hash SHA-256** da senha:

```python
senha_hash = hashlib.sha256(senha.encode()).hexdigest()
query = "SELECT * FROM usuarios WHERE username = ? AND password_hash = ?"
cursor.execute(query, (usuario, senha_hash))
```

Com isso, os valores enviados são tratados como dados e não como parte do comando SQL. A senha também deixa de ser comparada em texto puro. Para fins didáticos, o exemplo usa SHA-256; em uma aplicação real, o recomendado é usar um algoritmo próprio para senhas, como **bcrypt**, **scrypt** ou **Argon2**, com salt.

> 🧪 **Testes em ambiente de estudo:** o teste de análise e revalidação foi feito no próprio código do projeto e a simulação de servidor no Hermes aconteceu em um laboratório isolado, sem alvo real. O objetivo é aprender a investigar e corrigir falhas com segurança.

---

## 🗂️ Estrutura do repositório

```
dio-agent-seguranca/
├── README.md                        Este guia
├── AGENTS.md                        Definição do agente (lida por qualquer harness)
├── CLAUDE.md                        Atalho para o Claude Code
├── .gitignore                       Arquivos que não vão para o Git
│
├── agent/
│   ├── App.py                       Exemplo de login usado no teste de SQL injection
│   ├── persona.md                   A personalidade e o tom do agente
│   ├── memory/
│   │   ├── student.md               Sua memória (privada, ignorada pelo Git)
│   │   └── student.example.md       Modelo sem dados, para começar
│   └── knowledge/
│       ├── dio-platform.md          O que é a DIO
│       ├── learning-experiences.md  Os formatos de aprendizado da DIO
│       └── security-basics.md       Fundamentos de Segurança da Informação
│
├── skills/
│   ├── README.md                    O que são skills
│   ├── study-plan/                  Skill: plano de estudos
│   ├── unblock-challenge/           Skill: destravar desafio
│   ├── explain-concept/             Skill: explicar conceito
│   ├── web-search/                  Skill: pesquisa na web com fontes
│   ├── portfolio-review/            Skill: revisão de portfólio e GitHub
│   ├── ai-builder-path/             Skill: caminho AI Builder
│   └── vulnerability-analysis/      Skill: análise de vulnerabilidades
│       ├── SKILL.md
│       └── README.md
│
├── docs/
│   ├── glossary.md                  Glossário de termos
│   └── youcom-mcp.md                Como conectar a busca do You.com (MCP)
│
└── prints/                          19 prints finais, em ordem (ver abaixo)
```

> 🔍 **Por que funciona em qualquer harness?** O coração do projeto é o arquivo `AGENTS.md`, um padrão aberto que harnesses modernos sabem ler. O `CLAUDE.md` apenas aponta para ele, então você pode usar o harness que preferir.

---

## 📸 Prints do processo

Os prints finais estão em [`prints/`](prints/), numerados na ordem do trabalho.

### 1. Teste de análise e correção do `agent/App.py`

**Código vulnerável antes da análise**

![Código do App.py com consulta SQL montada por f-string](prints/01-app-vulneravel-antes.png)

**Análise do Hermes apontando a SQL injection**

![Resposta do Hermes identificando SQL injection e orientando a correção](prints/02-analise-antes-hermes.png)

**Código corrigido com consulta parametrizada e hash da senha**

![App.py corrigido com placeholders e hash SHA-256](prints/03-app-corrigido.png)

**Pedido de revalidação e confirmação do Hermes**

![Prompt pedindo revalidação da correção](prints/04-prompt-revalidacao.png)

![Confirmação do Hermes de que a SQL injection foi mitigada](prints/05-confirmacao-depois-hermes.png)

### 2. Arquivos da especialização

**`skills/vulnerability-analysis/SKILL.md` (5 partes)**

![SKILL.md parte 1](prints/06-skill-01.png)

![SKILL.md parte 2](prints/07-skill-02.png)

![SKILL.md parte 3](prints/08-skill-03.png)

![SKILL.md parte 4](prints/09-skill-04.png)

![SKILL.md parte 5](prints/10-skill-05.png)

**Base de conhecimento, persona e registro no AGENTS.md**

![security-basics.md](prints/11-security-basics.png)

![persona.md com a Especialização em Segurança](prints/12-persona.png)

![AGENTS.md com a skill de análise de vulnerabilidades](prints/13-agents.png)

### 3. Teste da skill de segurança no Hermes

O teste foi uma simulação em um laboratório isolado, sem servidor real: o cenário de "servidor Ubuntu exposto" faz parte do exercício e é esclarecido no print 16.

**Prompt inicial**

![Prompt inicial do teste da skill](prints/14-teste-skill-01-prompt.png)

**Hermes pede a versão do sistema antes de sugerir qualquer teste**

![Hermes explica o comando cat /etc/os-release e pergunta a versão](prints/15-teste-skill-02-resposta.png)

**Contexto informado: laboratório isolado com Ubuntu Server 22.04 LTS**

![Resposta informando o cenário de laboratório isolado](prints/16-teste-skill-03-contexto.png)

**Hermes pergunta o foco da análise antes de continuar**

![Hermes pergunta se o foco é a configuração geral ou um serviço específico](prints/17-teste-skill-04-pergunta-foco.png)

**Cenário do serviço SSH e tentativas de login malsucedidas**

![Descrição do serviço SSH com tentativas de login falhando](prints/18-teste-skill-05-servico.png)

**Hermes explica o risco e propõe uma verificação somente leitura**

![Hermes explica que tentativas de login malsucedidas não confirmam vulnerabilidade e sugere sshd -T](prints/19-teste-skill-06-risco.png)

---

## 📖 Glossário rápido

Termos como *agente*, *harness*, *skill* e *prompt* estão explicados com analogias simples no **[Glossário completo](docs/glossary.md)**. Se algum termo soar estranho, comece por lá.

---

## 💬 Sobre este projeto

O DIO Agent foi criado para acompanhar você desde o início dos Bootcamps e Formações da DIO. A ideia é simples: aprender na era da IA fica mais fácil quando você tem um mentor disponível a qualquer hora.

Bons estudos, e vem com a gente. 🚀
