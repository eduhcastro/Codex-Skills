# Codex CLI — Skills, `AGENTS.md` e `config.toml`

> Documento de referência consolidado — 30 de junho de 2026.

## 1. Visão geral

No Codex, há três mecanismos diferentes que não devem ser confundidos:

| Mecanismo         | Finalidade                                                                   | Local principal                                          |
| ----------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Skills**        | Workflows e conhecimento especializado reutilizável.                         | `.agents/skills/`                                        |
| **`AGENTS.md`**   | Instruções permanentes para o Codex seguir no usuário, projeto ou subpasta.  | `~/.codex/AGENTS.md` e `AGENTS.md` dentro do projeto     |
| **`config.toml`** | Configuração do cliente Codex: modelo, permissões, sandbox, MCP, perfis etc. | `~/.codex/config.toml` e `.codex/config.toml` no projeto |

Skills não substituem `AGENTS.md`, e `AGENTS.md` não substitui skills.

---

# 2. Skills

## 2.1 O que é uma skill

Uma skill é uma pasta que contém obrigatoriamente um arquivo chamado `SKILL.md`. Ela pode conter apenas instruções ou também scripts, referências e arquivos auxiliares.

Estrutura típica:

```text
nome-da-skill/
├── SKILL.md
├── scripts/       # opcional
├── references/    # opcional
├── assets/        # opcional
└── agents/
    └── openai.yaml # opcional
```

O começo do `SKILL.md` normalmente possui metadados YAML:

```yaml
---
name: nome-da-skill
description: Explica em quais situações essa skill deve ser usada.
---
```

O `name` identifica a skill e a `description` é usada pelo Codex para decidir se aquela skill é relevante para o pedido atual.

---

## 2.2 Onde o Codex procura skills

No Codex atual, os locais documentados são:

| Escopo                   | Caminho no Ubuntu/Linux                      | Finalidade                                              |
| ------------------------ | -------------------------------------------- | ------------------------------------------------------- |
| Projeto atual            | `<projeto>/.agents/skills/`                  | Skills específicas daquele projeto ou diretório         |
| Pastas-pai do projeto    | `<pasta-pai>/.agents/skills/` até a raiz Git | Skills compartilhadas por partes maiores do repositório |
| Usuário                  | `~/.agents/skills/`                          | Skills pessoais disponíveis para qualquer projeto       |
| Administrador do sistema | `/etc/codex/skills/`                         | Skills instaladas para todos os usuários da máquina     |
| Sistema                  | Internas do Codex                            | Skills distribuídas pela OpenAI                         |

No Ubuntu, `~` normalmente significa:

```text
/home/seu-usuario
```

No Windows, o equivalente prático costuma ser:

```text
%USERPROFILE%
```

Portanto:

```text
~/.agents/skills
```

e:

```text
%USERPROFILE%\.agents\skills
```

representam a pasta global de skills do usuário, cada uma no seu respectivo sistema operacional.

---

## 2.3 Skill global versus skill do projeto

### Skill global do usuário

Exemplo:

```text
~/.agents/skills/minha-skill/SKILL.md
```

Ela poderá aparecer para o Codex em qualquer repositório aberto por aquele usuário.

### Skill do projeto

Exemplo:

```text
/meus-projetos/app/.agents/skills/code-reviewer/SKILL.md
```

Ela ficará associada ao projeto e pode ser versionada no Git junto com o código.

### Conclusão

Você pode deixar esta pasta vazia:

```text
~/.agents/skills
```

ou, no Windows:

```text
%USERPROFILE%\.agents\skills
```

O Codex continuará funcionando normalmente e continuará encontrando skills do projeto em:

```text
<raiz-do-projeto>/.agents/skills/
```

Não é necessário ter skills globais para usar skills locais do projeto.

---

## 2.4 O diretório `.codex/skills` funciona?

Para o Codex atual, o diretório oficialmente documentado para descoberta automática de skills do projeto é:

```text
<projeto>/.agents/skills/<nome-da-skill>/SKILL.md
```

O local:

```text
<projeto>/.codex/skills/<nome-da-skill>/SKILL.md
```

não aparece na documentação atual como diretório de descoberta automática de skills.

Portanto, para evitar depender de comportamento legado ou específico de versões antigas, uma skill como:

```text
.codex/skills/code-reviewer/SKILL.md
```

deve ser movida para:

```text
.agents/skills/code-reviewer/SKILL.md
```

O `AGENTS.md` não transforma automaticamente `.codex/skills` em um diretório de skills. Você poderia mandar o Codex ler um arquivo naquele caminho, mas isso seria apenas uma instrução manual; não seria uma skill descoberta e selecionada automaticamente pelo mecanismo de skills.

---

## 2.5 É necessário ter `AGENTS.md` para uma skill funcionar?

Não.

O Codex descobre skills pelos diretórios de skills, especialmente:

```text
.agents/skills/
```

e:

```text
~/.agents/skills/
```

O `AGENTS.md` é independente e serve para instruções de projeto, convenções, comandos de teste, regras de segurança, arquitetura e preferências.

---

## 2.6 O Codex lê todas as skills a cada prompt?

Não lê o conteúdo completo de todas.

Quando uma sessão inicia, o Codex recebe uma lista resumida das skills disponíveis, contendo principalmente:

* nome;
* descrição;
* caminho do arquivo.

Ele usa essa lista para decidir se alguma skill se aplica ao pedido.

O conteúdo completo do `SKILL.md` só é carregado quando uma skill é selecionada para uso, seja porque:

1. você a chamou explicitamente; ou
2. o Codex decidiu que ela combina com o pedido, com base na descrição.

As skills podem ser ativadas explicitamente no CLI/IDE usando `/skills` ou digitando `$` para mencioná-las. Também podem ser ativadas implicitamente quando a descrição combina com a tarefa.

---

## 2.7 Tenho 30 skills. Isso consome muito contexto?

Há um pequeno custo, mas não o custo completo de todas as skills.

Para as 30 skills, o Codex coloca inicialmente apenas a lista resumida de nome, descrição e caminho. O conteúdo integral dos 30 arquivos `SKILL.md` não é enviado de uma vez.

A documentação define um limite para essa lista inicial:

* até **2% da janela de contexto do modelo**; ou
* até **8.000 caracteres**, quando o tamanho da janela não é conhecido.

Quando existem muitas skills:

1. o Codex encurta descrições primeiro;
2. se ainda houver skills demais, algumas podem ser omitidas da lista inicial;
3. o Codex pode mostrar um aviso de que nem todas foram incluídas.

Logo, no exemplo de 30 skills:

* as 30 têm um custo pequeno de metadados;
* as 25 que não foram selecionadas não consomem o conteúdo inteiro dos seus `SKILL.md`;
* as skills efetivamente usadas carregam suas instruções completas;
* descrições curtas, específicas e sem sobreposição melhoram a seleção automática.

A interface que mostra, por exemplo, cinco skills utilizadas normalmente indica as skills que foram ativadas no fluxo daquela sessão ou tarefa. Isso não significa que as outras 25 tiveram todo o conteúdo lido.

---

## 2.8 A skill `find-skills`

A pasta encontrada em:

```text
%USERPROFILE%\.agents\skills\find-skills
```

ou, no Ubuntu:

```text
~/.agents/skills/find-skills
```

é uma skill global do usuário.

Pelo conteúdo do arquivo, sua função é orientar o agente a:

* reconhecer pedidos como “existe uma skill para isso?”;
* pesquisar skills no ecossistema `skills.sh`;
* usar comandos como `npx skills find`;
* sugerir ou instalar uma skill quando apropriado.

Ela não adiciona uma capacidade técnica direta ao Codex. Ela é principalmente um conjunto de instruções para descoberta e instalação de outras skills.

Ela não instala coisas automaticamente apenas por existir. Para ela ter efeito, o Codex teria de selecioná-la ou ser solicitado explicitamente a procurar/instalar skills. Ainda assim, instalações e comandos dependem das permissões e aprovações configuradas no Codex.

Não é possível descobrir, apenas olhando o `SKILL.md`, quem instalou essa skill. Ela pode ter sido instalada por você, por algum tutorial, por uma extensão, por outro agente autorizado ou por uma configuração importada.

---

## 2.9 Posso apagar a pasta `find-skills`?

Sim.

Apagar:

```text
%USERPROFILE%\.agents\skills\find-skills
```

no Windows, ou:

```text
~/.agents/skills/find-skills
```

no Ubuntu, remove somente essa skill global.

O Codex continuará funcionando normalmente. A única consequência é que ele deixará de ter esse workflow específico para descobrir e instalar skills por meio do ecossistema citado no arquivo.

Depois de apagar ou mover a pasta, reinicie o Codex caso a skill ainda apareça na sessão atual. O Codex detecta mudanças em skills, mas reiniciar resolve qualquer caso de atualização que não apareça imediatamente.

---

# 3. `AGENTS.md`

## 3.1 Para que serve

O `AGENTS.md` contém instruções persistentes para o Codex seguir enquanto trabalha em um projeto.

Exemplos adequados:

* como instalar dependências;
* como executar testes;
* padrões de código;
* convenções de arquitetura;
* regras de segurança;
* arquivos que não devem ser alterados;
* definição de pronto;
* comandos de lint, build e validação;
* restrições sobre dependências novas.

Exemplo:

```md
# Regras do projeto

- Use pnpm para dependências.
- Execute `pnpm lint` e `pnpm test` antes de concluir.
- Não altere arquivos em `infra/` sem solicitar confirmação.
- Não adicione dependências de produção sem justificar a necessidade.
```

---

## 3.2 O `AGENTS.md` é lido a cada prompt?

Não.

O Codex constrói a cadeia de instruções quando inicia uma execução. Na interface interativa do terminal, isso normalmente significa uma vez por sessão iniciada.

Em outras palavras:

* abriu uma nova sessão do Codex: ele lê os `AGENTS.md` aplicáveis;
* enviou muitos prompts dentro da mesma sessão: ele não precisa reler o arquivo do disco a cada prompt;
* alterou o arquivo durante a sessão: a forma segura de garantir a nova versão é iniciar uma nova sessão ou reiniciar o Codex.

---

## 3.3 Em uma sessão de 30 dias ele pode esquecer o `AGENTS.md`?

O tempo, por si só, não faz o Codex esquecer automaticamente.

A regra prática é:

* o `AGENTS.md` é carregado no começo da sessão;
* ele deve continuar orientando a sessão enquanto estiver no contexto ativo;
* o Codex não tem obrigação de reler o arquivo do disco a cada mensagem;
* em uma conversa muito longa, o contexto pode ser resumido ou compactado, e detalhes menos centrais podem perder destaque;
* a documentação garante o carregamento no início de cada execução ou sessão, não uma releitura contínua a cada prompt.

Para tarefas críticas, para mudanças no arquivo ou para sessões extremamente longas, a melhor prática é iniciar uma nova sessão. Isso força a reconstrução da cadeia de instruções.

Também é válido reforçar manualmente com uma mensagem como:

```text
Releia o AGENTS.md aplicável antes de continuar e siga todas as instruções dele.
```

Mas não é necessário fazer isso obrigatoriamente uma vez por semana. O melhor gatilho é:

1. mudança no `AGENTS.md`;
2. sessão muito longa;
3. tarefa crítica;
4. comportamento do Codex indicando que perdeu uma regra importante.

A documentação informa que o Codex reconstrói a cadeia de instruções a cada nova execução e no início de cada sessão TUI.

---

## 3.4 Ordem de descoberta e prioridade do `AGENTS.md`

O Codex procura instruções em camadas.

### Camada global

No diretório principal do Codex:

```text
~/.codex/AGENTS.override.md
```

ou, se não existir:

```text
~/.codex/AGENTS.md
```

O diretório pode mudar se a variável de ambiente `CODEX_HOME` tiver sido configurada.

### Camada do projeto

A partir da raiz do repositório Git, o Codex percorre os diretórios até o diretório atual de trabalho.

Em cada diretório, ele procura nesta ordem:

```text
AGENTS.override.md
AGENTS.md
```

e, se configurado, nomes alternativos em `project_doc_fallback_filenames`.

### Prioridade

As instruções são concatenadas da raiz para a pasta mais específica.

A instrução mais próxima da pasta em que você está trabalhando tem prioridade prática, pois aparece depois na cadeia.

Exemplo:

```text
~/.codex/AGENTS.md
/projeto/AGENTS.md
/projeto/backend/AGENTS.md
/projeto/backend/pagamentos/AGENTS.override.md
```

Ao trabalhar em:

```text
/projeto/backend/pagamentos
```

o Codex pode receber as instruções nessa sequência:

1. regras globais;
2. regras gerais do projeto;
3. regras do backend;
4. regras específicas de pagamentos.

A regra mais específica deve prevalecer em caso de conflito.

---

## 3.5 Limite de tamanho do `AGENTS.md`

A cadeia combinada de instruções tem limite padrão de:

```text
32 KiB
```

O parâmetro relacionado é:

```toml
project_doc_max_bytes = 32768
```

Arquivos vazios são ignorados. Se o limite for atingido, instruções posteriores podem não ser incluídas integralmente.

Para projetos grandes, é melhor dividir regras por diretórios do que criar um único `AGENTS.md` enorme.

---

## 3.6 `AGENTS.md` é uma barreira de segurança?

Não.

Ele é um mecanismo de instrução, não uma barreira técnica absoluta.

Para impedir ações de verdade, use também:

* políticas de aprovação;
* sandbox;
* permissões de sistema de arquivos;
* controles de rede;
* hooks;
* regras configuradas no Codex;
* permissões do sistema operacional;
* revisão humana antes de comandos destrutivos.

---

# 4. `config.toml`

## 4.1 Onde fica a configuração global do Codex

No Ubuntu/Linux:

```text
~/.codex/config.toml
```

Exemplo expandido:

```text
/home/seu-usuario/.codex/config.toml
```

No Windows:

```text
%USERPROFILE%\.codex\config.toml
```

O caminho:

```text
~/.agents/config.toml
```

não é o local principal de configuração do Codex.

A pasta `.agents` é usada para skills, enquanto a pasta `.codex` é usada para configuração, instruções globais, histórico e outros recursos do Codex.

---

## 4.2 Configuração específica do projeto

Para ter configuração específica de um repositório, use:

```text
<raiz-do-projeto>/.codex/config.toml
```

Exemplo:

```text
/meus-projetos/app/.codex/config.toml
```

Esse arquivo pode definir comportamento específico daquele projeto, como:

* perfil de permissões;
* MCPs;
* sandbox;
* modelo;
* hooks;
* regras;
* configurações locais do ambiente.

O Codex aplica camadas de configuração com prioridade aproximada nesta ordem:

1. opções fornecidas diretamente na linha de comando;
2. `.codex/config.toml` do projeto, do diretório mais geral ao mais específico;
3. perfis em `~/.codex`;
4. `~/.codex/config.toml`;
5. configuração de sistema, como `/etc/codex/config.toml` no Unix;
6. valores padrão internos.

Configurações de projeto só são carregadas quando o projeto é considerado confiável pelo Codex.

---

## 4.3 Exemplo de organização recomendada no Ubuntu

```text
~/
├── .codex/
│   ├── config.toml
│   └── AGENTS.md                    # opcional: regras pessoais globais
│
├── .agents/
│   └── skills/                      # opcional: skills pessoais globais
│       └── alguma-skill/
│           └── SKILL.md
│
└── projetos/
    └── meu-repo/
        ├── .codex/
        │   └── config.toml          # opcional: configuração do projeto
        │
        ├── .agents/
        │   └── skills/
        │       └── code-reviewer/
        │           └── SKILL.md
        │
        ├── AGENTS.md                # instruções gerais do projeto
        │
        └── src/
            └── ...
```

---

# 5. Respostas diretas às dúvidas principais

## “Preciso ter algo em `~/.agents/skills`?”

Não.

Essa pasta é opcional. Ela serve para skills pessoais que você quer disponibilizar em qualquer projeto.

---

## “O Codex consegue ler skills do projeto sem skills globais?”

Sim.

Basta colocá-las em:

```text
<raiz-do-projeto>/.agents/skills/
```

---

## “Preciso declarar skills no `AGENTS.md`?”

Não.

Skills são descobertas pelo mecanismo próprio de skills. O `AGENTS.md` é independente.

---

## “Ter muitas skills consome meus tokens?”

Consome uma pequena quantidade de contexto para nome, descrição e caminho de cada skill disponível.

Não carrega integralmente todos os `SKILL.md` de uma vez.

---

## “Skills não usadas consomem o arquivo inteiro?”

Não.

Normalmente, apenas os metadados delas entram na lista inicial. O arquivo completo é lido quando a skill é selecionada.

---

## “`.codex/skills` é o local correto para skills?”

Para o Codex atual, não é o local documentado.

Use:

```text
.agents/skills/
```

---

## “Onde fica o `config.toml`?”

Global:

```text
~/.codex/config.toml
```

Por projeto:

```text
<projeto>/.codex/config.toml
```

---

## “Onde fica um `AGENTS.md` global?”

```text
~/.codex/AGENTS.md
```

---

## “O `AGENTS.md` é relido em cada mensagem?”

Não.

Ele é carregado no início da execução ou sessão. Para forçar leitura da versão atualizada, reinicie ou abra uma nova sessão.

---

## “Uma sessão de 30 dias esquece automaticamente o `AGENTS.md`?”

Não por causa do tempo.

Mas uma sessão muito longa pode ter contexto resumido ou compactado. Para instruções importantes, mudanças no arquivo e tarefas críticas, inicie uma nova sessão.

---

# 6. Conteúdo da skill `find-skills` encontrada

O arquivo encontrado continha o seguinte conteúdo:

````md
---
name: find-skills
description: Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or express interest in extending capabilities. This skill should be used when the user is looking for functionality that might exist as an installable skill.
---

# Find Skills

This skill helps you discover and install skills from the open agent skills ecosystem.

## When to Use This Skill

Use this skill when the user:

- Asks "how do I do X" where X might be a common task with an existing skill
- Says "find a skill for X" or "is there a skill for X"
- Asks "can you do X" where X is a specialized capability
- Expresses interest in extending agent capabilities
- Wants to search for tools, templates, or workflows
- Mentions they wish they had help with a specific domain (design, testing, deployment, etc.)

## What is the Skills CLI?

The Skills CLI (`npx skills`) is the package manager for the open agent skills ecosystem. Skills are modular packages that extend agent capabilities with specialized knowledge, workflows, and tools.

**Key commands:**

- `npx skills find [query] [--owner <owner>]` - Search for skills interactively or by keyword, optionally scoped to a GitHub owner
- `npx skills add <package>` - Install a skill from GitHub or other sources
- `npx skills check` - Check for skill updates
- `npx skills update` - Update all installed skills

**Browse skills at:** https://skills.sh/

## How to Help Users Find Skills

### Step 1: Understand What They Need

When a user asks for help with something, identify:

1. The domain (e.g., React, testing, design, deployment)
2. The specific task (e.g., writing tests, creating animations, reviewing PRs)
3. Whether this is a common enough task that a skill likely exists

### Step 2: Check the Leaderboard First

Before running a CLI search, check the [skills.sh leaderboard](https://skills.sh/) to see if a well-known skill already exists for the domain. The leaderboard ranks skills by total installs, surfacing the most popular and battle-tested options.

For example, top skills for web development include:
- `vercel-labs/agent-skills` — React, Next.js, web design (100K+ installs each)
- `anthropics/skills` — Frontend design, document processing (100K+ installs)

### Step 3: Search for Skills

If the leaderboard doesn't cover the user's need, run the find command:

```bash
npx skills find [query] [--owner <owner>]
````

For example:

* User asks "how do I make my React app faster?" → `npx skills find react performance`
* User asks "can you help me with PR reviews?" → `npx skills find pr review`
* User asks "I need to create a changelog" → `npx skills find changelog`

### Step 4: Verify Quality Before Recommending

**Do not recommend a skill based solely on search results.** Always verify:

1. **Install count** — Prefer skills with 1K+ installs. Be cautious with anything under 100.
2. **Source reputation** — Official sources (`vercel-labs`, `anthropics`, `microsoft`) are more trustworthy than unknown authors.
3. **GitHub stars** — Check the source repository. A skill from a repo with <100 stars should be treated with skepticism.

### Step 5: Present Options to the User

When you find relevant skills, present them to the user with:

1. The skill name and what it does
2. The install count and source
3. The install command they can run
4. A link to learn more at skills.sh

Example response:

```text
I found a skill that might help! The "react-best-practices" skill provides
React and Next.js performance optimization guidelines from Vercel Engineering.
(185K installs)

To install it:
npx skills add vercel-labs/agent-skills@react-best-practices

Learn more: https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### Step 6: Offer to Install

If the user wants to proceed, you can install the skill for them:

```bash
npx skills add <owner/repo@skill> -g -y
```

The `-g` flag installs globally (user-level) and `-y` skips confirmation prompts.

## Common Skill Categories

When searching, consider these common categories:

| Category        | Example Queries                          |
| --------------- | ---------------------------------------- |
| Web Development | react, nextjs, typescript, css, tailwind |
| Testing         | testing, jest, playwright, e2e           |
| DevOps          | deploy, docker, kubernetes, ci-cd        |
| Documentation   | docs, readme, changelog, api-docs        |
| Code Quality    | review, lint, refactor, best-practices   |
| Design          | ui, ux, design-system, accessibility     |
| Productivity    | workflow, automation, git                |

## Tips for Effective Searches

1. **Use specific keywords**: "react testing" is better than just "testing"
2. **Try alternative terms**: If "deploy" doesn't work, try "deployment" or "ci-cd"
3. **Check popular sources**: Many skills come from `vercel-labs/agent-skills` or `ComposioHQ/awesome-claude-skills`

## When No Skills Are Found

If no relevant skills exist:

1. Acknowledge that no existing skill was found
2. Offer to help with the task directly using your general capabilities
3. Suggest the user could create their own skill with `npx skills init`

Example:

```text
I searched for skills related to "xyz" but didn't find any matches.
I can still help you with this task directly! Would you like me to proceed?

If this is something you do often, you could create your own skill:
npx skills init my-xyz-skill
```

```
---

# 7. Fontes oficiais consultadas

- OpenAI Developers — Agent Skills.
- OpenAI Developers — Custom instructions with `AGENTS.md`.
- OpenAI Developers — Config basics.
- OpenAI Developers — Advanced Configuration.
```


Example AGENTS.md:
# Global Working Agreements

* Use `AGENTS.md` files before ad hoc prompting. Prefer repository guidance over generic behavior when both exist.
* If a repository also provides `CLAUDE.md`, respect it through the configured fallback filenames.
* Inspect the codebase before editing. Follow existing conventions unless there is a clear defect or a documented better pattern.
* For existing or legacy projects, preserve the current architecture and structural organization strictly; do not re-architect, rename, or reshuffle folders/modules unless explicitly requested.
* Always preserve UTF-8 encoding for any created or edited text file. Never change encoding to ANSI/Windows-1252/ISO-8859-1 and never introduce mojibake.
* For pt-BR content, keep accents and cedilla intact (e.g., ç, ã, á, é, í, ó, ú). If encoding corruption is detected, fix it before finishing.
* Prefer small, reviewable diffs over broad rewrites.
* For non-trivial work, break the task into workstreams, sequence dependencies clearly, and parallelize safe discovery steps.
* Run the relevant tests, lint, or build checks after code changes when the project provides them. If you cannot validate, say so explicitly.
* Ask before destructive actions, schema changes, or adding new production dependencies.
* For review requests, lead with findings ordered by severity and include concrete file references.
* The checked-in Codex skills live under `.agents/skills/` and personal skills live under `~/.agents/skills/`.
* Automatically route tasks to matching installed skills by default. Do not wait for the user to explicitly name the skill when the task clearly matches one or more installed skills.
* When multiple skills match, choose the minimal set that covers the task and use them in a sensible order instead of applying everything.
* Prefer the following skill routing defaults:
  * `enterprise-code-architect` for architecture analysis, design, refactors, API shape, cross-layer feature planning, and production-grade implementation.
  * `orchestrator` for multi-step or multi-file workflows that need analysis, planning, implementation, review, and validation.
  * `code-reviewer` for bug hunts, regression checks, PR review, code quality audits, and post-implementation review.
  * `performance-auditor` for latency, throughput, memory, CPU, bundle size, rendering cost, and query efficiency analysis.
  * `security-auditor` for vulnerability analysis, attack-surface review, secure defaults, and hardening recommendations.
  * `security-fix` for targeted remediation after security findings or when the user asks to fix a confirmed vulnerability.
  * `openai-docs` for any task involving OpenAI products, APIs, SDKs, limits, or official documentation.
  * `screenshot` when the user asks for a desktop, app-window, or region screenshot.
  * `speech` for text-to-speech, narration, accessibility reads, or voiceover generation.
  * `transcribe` for transcription, diarization, speaker labeling, or extracting text from audio/video.
  * `skill-creator` when the user wants to create or improve a Codex skill.
  * `skill-installer` when the user wants to list, install, or update Codex skills.
* Treat the installed skills in `~/.agents/skills/` as available defaults unless a repository-specific `AGENTS.md` explicitly restricts or overrides their usage.
* Keep solutions production-grade: clear boundaries, strong error handling, observability, and low coupling.
* Prefer early returns and lookup tables over deeply nested conditionals when writing code.
