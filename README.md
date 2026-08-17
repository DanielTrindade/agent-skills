# agent-skills

Coleção pessoal de **skills** — pacotes de instruções em Markdown que ensinam um assistente de IA a executar uma tarefa específica seguindo um procedimento fixo, em vez de improvisar a cada pedido.

O formato é propositalmente simples e **agnóstico de ferramenta**: cada skill é uma pasta com um `SKILL.md` e, opcionalmente, arquivos de referência. Funciona nativamente no Claude Code / Claude Desktop, e pode ser usada com qualquer outro LLM colando o conteúdo no contexto (detalhes em [Como usar](#como-usar)).

---

## Skills disponíveis

| Skill | O que faz | Idioma dos textos gerados |
|---|---|---|
| [`escrita-cc`](skills/escrita-cc) | Escreve e revisa textos acadêmicos e técnicos de Ciência da Computação seguindo normas SBC, ABNT e português instrumental | Português (pt-BR) |

---

## `escrita-cc` — Escrita para Ciência da Computação

Transforma o assistente em um revisor/redator que conhece as normas brasileiras de escrita acadêmica em computação. Em vez de devolver um texto genérico "acadêmico-soando", ele segue um fluxo fixo: classifica o tipo de texto → carrega a norma correta → coleta as informações que faltam → redige → passa por um checklist de verificação antes de entregar.

### O que ela cobre

**Tipos de texto suportados**

- **Artigo científico** para conferências/simpósios no modelo **SBC** (estrutura, resumo/abstract, seções numeradas, citações `[Sobrenome Ano]`, limites de páginas)
- **Trabalho acadêmico** no padrão **ABNT** — TCC, monografia, relatório final (NBR 14724, 6023, 10520:2023, 6028, 6024)
- **Textos curtos** — resumo acadêmico, resenha crítica, fichamento, resposta dissertativa de prova
- **Relatório técnico** de laboratório/prática (objetivo → materiais → procedimento → resultados → discussão → conclusão)
- **Material didático** — enunciados de exercícios, listas e questões de múltipla escolha, com gabarito e critérios de correção
- **Revisão de texto pronto** — modo dedicado que aponta problemas em três níveis (estrutura, linguagem, normalização) antes de reescrever

**Regras de linguagem aplicadas** (ver [`references/estilo.md`](skills/escrita-cc/references/estilo.md))

- Impessoalidade: proíbe 1ª pessoa do singular e opinião sem sustentação; exige voz única no texto inteiro (partícula "se" **ou** "nós", nunca as duas misturadas)
- Concisão: frases de até ~30 palavras, uma ideia por parágrafo, eliminação de clichês vazios ("é importante ressaltar que", "através de", "tem como objetivo realizar a implementação de")
- Precisão: exige quantificação ("reduziu de 12 s para 3 s (75%)" em vez de "ficou muito mais rápido")
- Terminologia técnica: política explícita sobre quando traduzir (*aprendizado de máquina*), quando manter em inglês com itálico e definição (*deadlock*), como tratar siglas e identificadores de código
- Tempos verbais corretos por seção (presente na introdução, pretérito perfeito na metodologia, etc.)
- Erros recorrentes em textos de computação: crase, "onde" para referência abstrata, gerundismo, "o mesmo" como pronome, estrangeirismos flexionados ("deletar", "printar")

### Garantia anti-invenção

A skill **proíbe explicitamente** inventar dados, resultados ou referências bibliográficas. Quando falta informação, o texto sai com marcadores visíveis — `[PREENCHER: ...]` e `[REFERÊNCIA NECESSÁRIA]` — e a entrega lista quais marcadores restaram. Isso vale mais do que parece: alucinação de referência ABNT é o modo de falha mais comum ao usar LLM para trabalho acadêmico.

### Casos de uso

<details>
<summary><strong>1. Escrever um artigo para submeter a um simpósio da SBC</strong></summary>

> "Preciso escrever um artigo para o SBRC sobre detecção de injeção de SQL em APIs REST usando análise estática. Tenho os resultados dos experimentos aqui: [dados]."

A skill monta a estrutura SBC completa (título, abstract em inglês, resumo em português com no máximo 10 linhas, seções numeradas de Introdução a Conclusão, Referências), aplica o formato de citação `[Silva et al. 2021]` e avisa que a formatação física fica a cargo do template LaTeX/Word oficial.
</details>

<details>
<summary><strong>2. Estruturar e revisar o TCC</strong></summary>

> "Revise o capítulo 3 do meu TCC" / "Qual a ordem correta dos elementos pré-textuais?"

Aplica NBR 14724 (estrutura obrigatória, margens, espaçamento, paginação a partir da Introdução), NBR 10520:2023 para citações — incluindo a regra nova de `(Silva, 2020)` em vez do antigo `(SILVA, 2020)` — e NBR 6023 para as referências.
</details>

<details>
<summary><strong>3. Resumo ou resenha de artigo lido na disciplina</strong></summary>

> "Faça uma resenha crítica deste paper."

Resumo segue NBR 6028 (150–500 palavras, texto corrido, sem opinião). Resenha sai em 4 blocos — identificação, síntese, análise crítica e recomendação — com a regra de que todo juízo precisa de critério explícito: "o livro é ótimo" é rejeitado; "destaca-se por apresentar exemplos executáveis em cada capítulo" é aceito.
</details>

<details>
<summary><strong>4. Montar lista de exercícios como professor/monitor</strong></summary>

> "Crie uma lista de 8 exercícios sobre listas encadeadas para a turma de Estrutura de Dados."

Cada questão sai com verbo de ação mensurável, contexto antes do comando, especificação completa (linguagem, entrada, saída, restrições), um objetivo de aprendizagem por questão, nível declarado (Básico/Intermediário/Avançado) em ordem crescente, e gabarito em seção separada com solução comentada e critérios de correção. Múltipla escolha vem com distratores plausíveis baseados em erros conceituais reais — nunca alternativas absurdas nem "todas as anteriores".
</details>

<details>
<summary><strong>5. Responder questão dissertativa de prova</strong></summary>

> "Responda: por que o uso de índices pode degradar o desempenho de escrita em um banco relacional?"

Estrutura em 3 movimentos: resposta direta na primeira frase, desenvolvimento com definição + mecanismo + exemplo concreto, e fechamento amarrando à pergunta.
</details>

<details>
<summary><strong>6. Relatório de laboratório</strong></summary>

> "Escreva o relatório da prática de comparação de algoritmos de ordenação."

Seções fixas com registro do ambiente (versões de linguagem, ferramentas, hardware), procedimento em pretérito perfeito, resultados em tabelas/figuras numeradas e citadas no texto, e discussão que interpreta os números em vez de só descrevê-los.
</details>

<details>
<summary><strong>7. Só "melhorar" um texto que você já escreveu</strong></summary>

> "Melhore este texto."

Entra no modo revisão: aponta problemas em três níveis na ordem (estrutura → linguagem → normalização), mostrando trecho original e reescrita sugerida, e só entrega a versão completa reescrita se você pedir.
</details>

### Estrutura da skill

```
skills/escrita-cc/
├── SKILL.md                        # fluxo em 6 etapas + modo revisão + checklist final
└── references/
    ├── estilo.md                   # regras de linguagem (obrigatórias para todos os tipos)
    ├── formato-sbc.md              # artigos de conferência no modelo SBC
    ├── abnt.md                     # NBR 14724 / 6023 / 10520:2023 / 6028 / 6024
    └── tipos-de-texto.md           # resumo, resenha, fichamento, dissertativa, relatório, exercícios
```

As referências são carregadas sob demanda: o assistente lê o `SKILL.md`, identifica o tipo de texto e abre só o arquivo relevante — o que mantém o consumo de contexto baixo mesmo com a base de regras grande.

---

## Como usar

### Claude Code (CLI ou desktop)

Clone o repositório e copie a skill para o diretório de skills:

```bash
git clone https://github.com/DanielTrindade/agent-skills.git
```

```bash
cp -r agent-skills/skills/escrita-cc ~/.claude/skills/
```

No Windows (PowerShell):

```bash
Copy-Item -Recurse agent-skills\skills\escrita-cc $env:USERPROFILE\.claude\skills\
```

A skill é ativada automaticamente quando o pedido casa com a descrição, ou explicitamente com `/escrita-cc`.

### Qualquer outro LLM (ChatGPT, Gemini, Copilot, LLM local…)

O conteúdo é Markdown puro, sem dependência de runtime. Duas formas:

1. **Contexto direto** — cole o `SKILL.md` no início da conversa (ou como *system prompt* / *custom instructions*) e anexe o arquivo de `references/` correspondente ao tipo de texto.
2. **Projeto / base de conhecimento** — em ferramentas com upload de arquivos (Projects, Gems, GPTs, NotebookLM), suba a pasta inteira da skill; o modelo consulta as referências conforme precisar.

O `SKILL.md` foi escrito como procedimento explícito e numerado justamente para sobreviver a essa portabilidade — ele não depende de nenhuma chamada de ferramenta específica.

---

## Escrever uma skill nova

Formato mínimo:

```
skills/<nome-da-skill>/
├── SKILL.md          # obrigatório
└── references/       # opcional
```

O `SKILL.md` começa com *frontmatter* YAML:

```yaml
---
name: nome-da-skill
description: O que a skill faz e QUANDO usá-la — inclua os gatilhos (palavras e situações) que devem ativá-la.
---
```

Duas coisas que fazem diferença na prática:

- **A `description` é o que decide o acionamento.** Descreva o quando, não só o quê, e liste termos concretos que o usuário provavelmente usará.
- **Escreva procedimento, não conselho.** "Redija bem" não muda comportamento; "frases com no máximo ~30 palavras; se passar, dividir em duas" muda. Sempre que possível, dê o par errado → certo.

---

## Licença

[MIT](LICENSE) — use, adapte e redistribua livremente.
