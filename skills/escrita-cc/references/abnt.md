# ABNT — Trabalhos Acadêmicos (TCC, monografia, relatórios)

Síntese operacional das normas relevantes. Se a instituição do usuário tiver manual próprio, ele prevalece.

Normas cobertas:
- **NBR 14724** — estrutura e apresentação de trabalhos acadêmicos
- **NBR 6023** — referências (versão 2018; há revisão de 2025 — se o usuário exigir a versão específica, confirmar com ele)
- **NBR 10520:2023** — citações
- **NBR 6028** — resumo
- **NBR 6024** — numeração progressiva de seções

## Estrutura do trabalho (NBR 14724) — ordem obrigatória

**Pré-textuais**: Capa (obrigatória) → Folha de rosto (obrigatória) → Errata (opcional) → Folha de aprovação (obrigatória em TCC) → Dedicatória (opcional) → Agradecimentos (opcional) → Epígrafe (opcional) → **Resumo em português (obrigatório)** → Resumo em língua estrangeira/Abstract (obrigatório) → Listas de ilustrações/tabelas/siglas/símbolos (opcionais) → **Sumário (obrigatório)**.

**Textuais**: **Introdução → Desenvolvimento → Conclusão**. Para trabalhos de computação, o desenvolvimento tipicamente se divide em: Fundamentação teórica; Trabalhos relacionados; Metodologia/Desenvolvimento (do sistema/pesquisa); Resultados e discussão.

**Pós-textuais**: **Referências (obrigatório)** → Glossário (opcional) → Apêndices (material do próprio autor, ex.: código-fonte, questionários) → Anexos (material de terceiros) → Índice (opcional).

## Formatação (NBR 14724)

- Papel A4; margens: esquerda e superior 3 cm, direita e inferior 2 cm.
- Fonte tamanho 12 (Arial ou Times New Roman), cor preta; espaçamento 1,5 entre linhas no corpo do texto.
- Espaçamento simples: citações longas, notas de rodapé, legendas e referências (com linha em branco entre uma referência e outra).
- Citações longas (mais de 3 linhas): recuo de 4 cm da margem esquerda, fonte menor (tamanho 10), sem aspas.
- Texto justificado; parágrafos com recuo de primeira linha de 1,25 cm.
- Paginação: contada a partir da folha de rosto, mas impressa somente a partir da Introdução, em algarismos arábicos no canto superior direito.
- Seções (NBR 6024): numeração progressiva `1`, `1.1`, `1.1.1`, até no máximo 5 níveis (a quinária); seções primárias iniciam em página nova; títulos sem ponto entre o número e o texto ("2 FUNDAMENTAÇÃO TEÓRICA"). Destaque tipográfico consistente por nível (ex.: primária em maiúsculas negrito; secundária em maiúsculas; terciária em negrito minúsculas).

## Resumo (NBR 6028)

- Parágrafo único, sem recuo; frases afirmativas na voz ativa e 3ª pessoa; verbo preferencialmente na 3ª pessoa do singular com partícula "se".
- Extensão para trabalhos acadêmicos: **150 a 500 palavras**.
- Sequência: contexto, objetivo, método, resultados, conclusão. Sem citações, fórmulas ou ilustrações.
- Logo abaixo: "Palavras-chave:" — 3 a 5 termos separados por ponto e vírgula, iniciados em minúscula (exceto nomes próprios), finalizados por ponto.

## Citações (NBR 10520:2023) — sistema autor-data

- **Citação indireta (paráfrase)**: sem aspas; página opcional. Ex.: `A modularização reduz o acoplamento (Pressman, 2016).` ou `Segundo Pressman (2016), a modularização reduz o acoplamento.`
- Grafia do autor na chamada entre parênteses (regra 2023): apenas a inicial maiúscula — `(Silva, 2020)`, e NÃO ~~(SILVA, 2020)~~ (forma da norma antiga; se a instituição exigir a antiga, seguir a instituição e avisar o usuário).
- **Citação direta curta (até 3 linhas)**: entre aspas duplas, no corpo do texto, com página obrigatória: `"..." (Silva, 2020, p. 45).`
- **Citação direta longa (mais de 3 linhas)**: bloco recuado 4 cm, fonte 10, sem aspas, espaçamento simples, com página.
- **Dois autores**: `(Silva; Souza, 2021)` — ponto e vírgula entre sobrenomes. **Três ou mais**: `(Silva et al., 2022)`.
- **Citação de citação (apud)**: usar somente se o original for inacessível: `(Dijkstra, 1968 apud Tanenbaum, 2015)`.
- **Site/documento sem autor pessoal**: entrada pela instituição ou pela primeira palavra do título em maiúsculas.

## Referências (NBR 6023) — modelos essenciais

Lista final em ordem alfabética, alinhada à esquerda, espaçamento simples, linha em branco entre entradas. Título da obra (livro/site) ou do periódico em **negrito**.

- **Livro**: `SOBRENOME, Nome. Título: subtítulo. 3. ed. Cidade: Editora, ano.`
- **Artigo de periódico**: `SOBRENOME, Nome. Título do artigo. Nome do Periódico, cidade, v. 10, n. 2, p. 45-67, 2020.`
- **Artigo em anais de evento**: `SOBRENOME, Nome. Título do artigo. In: NOME DO EVENTO, 15., 2021, Cidade. Anais [...]. Cidade: SBC, 2021. p. 1-12.`
- **Documento online**: acrescentar ao final `Disponível em: URL. Acesso em: 10 ago. 2026.` (data de acesso obrigatória para material online).
- **Software/repositório**: `AUTOR/ORGANIZAÇÃO. Nome do software. Versão X.Y. Ano. Disponível em: URL. Acesso em: data.`

Regra de integridade: toda obra citada aparece nas referências e vice-versa. Nunca criar entradas fictícias — usar `[REFERÊNCIA NECESSÁRIA]` quando o usuário não fornecer a fonte.
