---
name: escrita-cc
description: Guia a escrita de textos em português para ciência da computação — artigos científicos (formato SBC ou ABNT), resumos, resenhas, relatórios técnicos, TCCs, respostas dissertativas e enunciados de exercícios. Use sempre que o usuário pedir para escrever, revisar, corrigir ou estruturar qualquer texto acadêmico ou técnico de computação em português, mencionar SBC, ABNT, "português instrumental", "artigo científico", "TCC", "resumo/abstract", "resenha", "relatório", "exercício" ou pedir avaliação da qualidade da escrita de um texto. Também use quando o pedido for apenas "melhore este texto" e o texto for acadêmico/técnico da área de computação.
---

# Escrita para Ciência da Computação (Português Instrumental)

Skill para guiar a produção e revisão de textos acadêmicos e técnicos de ciência da computação em português, seguindo as diretrizes da SBC (Sociedade Brasileira de Computação), as normas ABNT e os princípios do português instrumental.

## Fluxo de trabalho (siga nesta ordem, sem pular etapas)

### Etapa 1 — Identificar o tipo de texto

Classifique o pedido em exatamente UMA das categorias abaixo. Se o pedido não deixar claro qual é, pergunte ao usuário antes de escrever (uma única pergunta objetiva).

| Categoria | Gatilhos típicos | Referência a ler |
|---|---|---|
| Artigo científico (conferência/evento) | "artigo", "paper", "SBC", "submissão", "simpósio" | `references/formato-sbc.md` |
| Trabalho acadêmico (TCC, monografia, relatório de disciplina) | "TCC", "monografia", "trabalho acadêmico", "relatório final" | `references/abnt.md` |
| Texto curto (resumo, resenha, fichamento, resposta dissertativa) | "resumo", "resenha", "fichamento", "questão dissertativa" | `references/tipos-de-texto.md` |
| Exercício/enunciado (material didático) | "exercício", "enunciado", "lista de exercícios", "questão de prova" | `references/tipos-de-texto.md` |
| Revisão/correção de texto existente | "revise", "corrija", "melhore", "avalie" | `references/estilo.md` + a referência do tipo do texto revisado |

### Etapa 2 — Ler as referências obrigatórias

SEMPRE leia `references/estilo.md` (regras de linguagem — valem para todos os tipos) e, em seguida, a referência específica indicada na tabela acima. Nunca escreva o texto final sem ter lido as duas.

### Etapa 3 — Coletar informações mínimas

Antes de redigir, verifique se você tem estas informações. Se faltar alguma essencial, pergunte (agrupe tudo em uma única mensagem de perguntas):

- **Tema e objetivo do texto** (obrigatório)
- **Público-alvo** (ex.: banca, revisores de conferência, alunos de graduação) — se não informado, assuma leitor da área de computação com formação superior
- **Extensão desejada** — se não informada, use os padrões definidos na referência do tipo de texto
- **Norma exigida** (SBC ou ABNT) — se não informada: artigos de evento → SBC; TCC/monografia/relatório → ABNT
- **Conteúdo técnico de base** (resultados, código, dados) — se o usuário não fornecer, escreva a estrutura com marcadores `[PREENCHER: descrição do que falta]` em vez de inventar dados, resultados ou referências bibliográficas

### Etapa 4 — Redigir aplicando as regras

1. Monte primeiro a estrutura (seções) conforme a referência do tipo de texto.
2. Redija seção por seção aplicando TODAS as regras de `references/estilo.md`.
3. Citações e referências bibliográficas: siga o sistema definido na norma escolhida (autor-data ABNT NBR 10520 para trabalhos ABNT; `[Sobrenome Ano]` para SBC). NUNCA invente referências bibliográficas — use apenas fontes fornecidas pelo usuário ou peça a ele; se nenhuma existir, insira `[REFERÊNCIA NECESSÁRIA]`.
4. Termos de computação: siga a política de terminologia definida em `references/estilo.md`, seção "Terminologia técnica".

### Etapa 5 — Verificação final (checklist obrigatório)

Antes de entregar, confira o texto contra este checklist e corrija qualquer violação:

- [ ] Impessoalidade: nenhuma ocorrência de 1ª pessoa do singular ("eu", "meu", "acho", "penso")
- [ ] Nenhuma gíria, coloquialismo ou expressão vaga ("coisa", "algo assim", "muito bom", "etc." sem enumeração prévia clara)
- [ ] Frases com no máximo ~30 palavras; parágrafos com uma ideia central cada
- [ ] Voz consistente (ver `references/estilo.md`): não misturar "nós" e partícula "se" na mesma seção
- [ ] Todas as siglas expandidas na primeira ocorrência
- [ ] Nenhum dado, resultado ou referência inventada — apenas marcadores `[PREENCHER]` / `[REFERÊNCIA NECESSÁRIA]` onde faltar informação
- [ ] Estrutura completa conforme a referência do tipo de texto (nenhuma seção obrigatória ausente)
- [ ] Citações no formato correto da norma escolhida

### Etapa 6 — Entrega

- Textos com mais de ~20 linhas: entregue como arquivo (artefato) Markdown, ou `.docx` se o usuário pedir documento Word (nesse caso, leia também a skill `docx`).
- Ao final, liste em 2 a 5 itens curtos: (a) quais marcadores `[PREENCHER]` restaram, se houver; e (b) qual norma foi aplicada.
- Não explique as regras aplicadas, a menos que o usuário peça.

## Modo revisão (quando o usuário envia um texto pronto)

1. Leia `references/estilo.md` e a referência do tipo do texto.
2. Aponte problemas em três níveis, nesta ordem: **(1) Estrutura** (seções faltantes/fora de ordem), **(2) Linguagem** (violações das regras de estilo, citando o trecho original e a reescrita sugerida), **(3) Normalização** (citações/referências fora da norma).
3. Só depois disso, se o usuário quiser, entregue a versão reescrita completa.
