# Estilo: Português Instrumental para Computação

Regras de linguagem obrigatórias para TODOS os textos produzidos com esta skill. Cada regra tem exemplos de "errado → certo" para eliminar ambiguidade.

## 1. Impessoalidade

Redija na 3ª pessoa. São aceitas exatamente duas vozes — escolha UMA e mantenha-a no texto inteiro (é proibido misturar):

- **Partícula apassivadora "se"** (padrão para ABNT/TCC): "Desenvolveu-se um algoritmo...", "Observa-se que..."
- **1ª pessoa do plural "nós" implícito** (aceito e comum em artigos SBC): "Desenvolvemos um algoritmo...", "Apresentamos os resultados..."

Proibido em qualquer caso:
- 1ª pessoa do singular: ~~"Eu desenvolvi"~~, ~~"meu sistema"~~
- Opinião sem sustentação: ~~"eu acho"~~, ~~"parece-me"~~, ~~"acredito que"~~ → substituir por afirmação sustentada: "Os resultados indicam que...", "Conforme [autor]..."

## 2. Objetividade e concisão

- Uma ideia central por parágrafo. Parágrafos de 3 a 6 frases.
- Frases com no máximo ~30 palavras. Se passar, dividir em duas.
- Evitar cadeias de orações subordinadas intercaladas. Máximo de uma oração intercalada por frase.
- Eliminar redundâncias e clichês acadêmicos vazios:
  - ~~"É importante ressaltar que X"~~ → "X"
  - ~~"No que diz respeito a"~~ → "Sobre" / "Quanto a"
  - ~~"Tem como objetivo realizar a implementação de"~~ → "Implementa"
  - ~~"através de"~~ (meio/instrumento) → "por meio de" / "com"
  - ~~"a nível de"~~ → "no nível de" / "em"
- Preferir verbos a nominalizações: ~~"fazer a validação dos dados"~~ → "validar os dados".

## 3. Precisão

- Quantificar sempre que possível: ~~"o algoritmo ficou muito mais rápido"~~ → "o algoritmo reduziu o tempo de execução de 12 s para 3 s (75%)".
- Sem termos vagos: ~~"coisa"~~, ~~"algo"~~, ~~"vários aspectos"~~, ~~"de certa forma"~~, ~~"basicamente"~~.
- "etc." só após enumeração de pelo menos três itens da mesma classe, e preferencialmente substituído por "entre outros".
- Afirmações de estado da arte, estatísticas ou comparações exigem citação. Sem fonte → inserir `[REFERÊNCIA NECESSÁRIA]`, nunca afirmar sem base.

## 4. Terminologia técnica (política obrigatória)

1. **Termo consagrado em português existe** → usar o termo em português: "aprendizado de máquina" (não ~~machine learning~~ solto), "banco de dados", "rede neural", "engenharia de software", "requisitos", "encadeamento" quando o contexto permitir.
2. **Termo sem tradução consagrada** → manter em inglês, em *itálico*, e definir na primeira ocorrência: "*deadlock* (bloqueio mútuo entre processos)", "*framework*", "*overfitting* (sobreajuste)".
3. **Siglas** → expandir na primeira ocorrência com a sigla entre parênteses: "Sociedade Brasileira de Computação (SBC)"; depois usar só a sigla. Siglas universalmente conhecidas na área (HTTP, API, SQL, CPU) dispensam expansão em artigos, mas NÃO em material didático para iniciantes.
4. **Identificadores de código** (nomes de funções, classes, variáveis, comandos) → sempre em fonte monoespaçada: `getUser()`, `SELECT`, `useState`.
5. Consistência: escolhido um termo (ex.: "encadeamento" ou "*thread*"), usar o MESMO termo no texto inteiro. Nunca alternar sinônimos para "variar o vocabulário".

## 5. Tempos verbais por seção (artigos e relatórios)

| Seção | Tempo | Exemplo |
|---|---|---|
| Resumo/Introdução (o que o trabalho faz) | Presente | "Este artigo apresenta..." |
| Trabalhos relacionados | Presente ou pretérito perfeito | "Silva (2020) propôs..." |
| Metodologia/Experimentos (o que foi feito) | Pretérito perfeito | "Foram executados 30 testes..." |
| Resultados | Pretérito perfeito para o obtido; presente para tabelas/figuras | "A Tabela 1 apresenta os tempos medidos." |
| Conclusão | Presente + pretérito | "Os resultados mostraram... Conclui-se que..." |

## 6. Elementos de apoio (figuras, tabelas, código)

- Toda figura, tabela e listagem de código DEVE ser numerada, ter legenda e ser citada no texto antes de aparecer ("como mostra a Figura 2").
- Legenda de figura: abaixo da figura. Legenda/título de tabela: acima da tabela.
- Trechos de código: apresentar como "Listagem N", com no máximo o necessário para o argumento (evitar despejar arquivos inteiros); explicar no parágrafo seguinte o que o trecho demonstra.
- Nunca escrever "a figura abaixo/acima" — sempre "a Figura N", pois a posição pode mudar na diagramação.

## 7. Coesão

- Conectar parágrafos com conectivos precisos, sem repetir sempre o mesmo. Repertório recomendado: adição ("além disso", "ademais"); contraste ("entretanto", "por outro lado", "contudo"); causa/consequência ("portanto", "assim", "dessa forma", "consequentemente"); exemplificação ("por exemplo", "a saber"); conclusão ("em síntese", "conclui-se que").
- Retomar termos pelo nome exato ou por pronome inequívoco. Evitar "o mesmo/a mesma" como pronome: ~~"o servidor e a configuração do mesmo"~~ → "o servidor e sua configuração".

## 8. Erros gramaticais recorrentes em textos de computação (verificar sempre)

- **Crase**: "acesso à base de dados" (com crase: a + a), "acesso a dados" (sem crase: palavra no plural sem artigo), "a partir de" (nunca com crase).
- **Concordância com "se"**: "Implementaram-se dois módulos" (verbo concorda com o sujeito paciente plural).
- **"Onde"** só para lugar físico. Para referência abstrata: "em que", "no qual": ~~"a função onde ocorre o erro"~~ → "a função em que ocorre o erro".
- **"Mesmo/mesma"** não substitui pronome (ver seção 7).
- **Gerundismo**: ~~"o sistema vai estar processando"~~ → "o sistema processará".
- **Estrangeirismo desnecessário flexionado**: ~~"deletar"~~ → "excluir/remover"; ~~"printar"~~ → "imprimir/exibir"; ~~"startar"~~ → "iniciar". (Em documentação informal citada pelo usuário, manter a escolha dele; em texto acadêmico, corrigir.)
