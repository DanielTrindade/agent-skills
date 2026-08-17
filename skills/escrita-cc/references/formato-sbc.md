# Formato SBC — Artigos para Conferências

Baseado no modelo oficial da Sociedade Brasileira de Computação (SBC) para artigos completos e resumidos de conferências. Quando o usuário fornecer o *call for papers* do evento, as regras do evento prevalecem sobre este documento.

## Estrutura obrigatória (nesta ordem)

1. **Título** — em português, centralizado; deve indicar o tema E a contribuição (evitar títulos genéricos: ~~"Um estudo sobre segurança"~~ → "Detecção de injeção de SQL em APIs REST com análise estática").
2. **Autores e afiliações** — nome completo, instituição, cidade–UF–país, e-mails.
3. **Abstract** — em inglês, máximo de 10 linhas.
4. **Resumo** — em português, máximo de 10 linhas, na primeira página. Deve conter, em sequência: contexto (1–2 frases), problema (1 frase), o que o trabalho propõe/faz (1–2 frases), método (1 frase), principal resultado (1–2 frases). Sem citações, sem siglas não expandidas, sem figuras.
5. **Seções numeradas** — estrutura canônica (adaptar nomes ao trabalho, manter a lógica):
   - **1. Introdução** — contexto → problema/lacuna → objetivo → contribuições (idealmente em lista) → organização do artigo (último parágrafo: "A Seção 2 apresenta...").
   - **2. Fundamentação teórica / Trabalhos relacionados** — conceitos necessários e comparação explícita com trabalhos anteriores (o que cada um fez e o que o presente trabalho faz de diferente).
   - **3. Método / Proposta** — arquitetura, algoritmos, decisões de projeto, com figuras/diagramas.
   - **4. Experimentos e resultados** — ambiente (hardware, versões de software), *datasets*, métricas, procedimento; resultados em tabelas/gráficos; análise (não apenas descrever números — interpretar).
   - **5. Conclusão** — retomar objetivo, sintetizar resultados, declarar limitações, indicar trabalhos futuros.
6. **Referências** — seção final, sem numeração de seção.

## Formatação física (modelo SBC)

- Papel A4, coluna simples; margens: 3 cm (superior), 2,5 cm (inferior), 3 cm (laterais); sem cabeçalho, rodapé ou número de página.
- Fonte Times, tamanho 12 no corpo; título do artigo em 16 negrito; nomes de autores em 12 negrito; afiliações em 12.
- Títulos de seção: 13 negrito, numerados (1., 2.); subseções: 12 negrito (1.1, 1.2). Numeração progressiva conforme a hierarquia, máximo recomendado de 3 níveis.
- Parágrafos com espaçamento simples e 6 pt de separação; recuo de 1,27 cm na primeira linha.
- Ao gerar o texto em Markdown, reproduzir a ESTRUTURA (ordem e numeração de seções, resumo/abstract, legendas); a formatação física fica a cargo do template LaTeX/Word oficial da SBC — mencione isso ao usuário na entrega.

## Citações e referências no padrão SBC

- Citação no texto: `[Sobrenome Ano]` — ex.: `[Knuth 1984]`; dois autores: `[Silva e Souza 2020]`; três ou mais: `[Silva et al. 2021]`. Quando o autor faz parte da frase: "Knuth (1984) demonstra que...".
- Lista de referências em ordem alfabética por sobrenome, no formato: `Sobrenome, I. e Sobrenome, I. (Ano). Título do artigo. Em/In Nome do veículo, volume(número):páginas.` Livro: `Sobrenome, I. (Ano). Título do livro. Editora, cidade, edição.`
- Toda referência listada deve ser citada no texto, e toda citação deve ter entrada na lista.

## Limites típicos

- Artigo completo: 8 a 12 páginas (verificar o evento). Artigo resumido (short paper): 4 a 6.
- Se o usuário não informar limite, pergunte ou indique explicitamente qual limite foi assumido na entrega.
