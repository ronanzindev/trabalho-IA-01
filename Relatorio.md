# Relatorio
## Questão 1
A base Communities and Crime contém indicadores socioeconômicos e criminais de comunidades norte-americanas. O objetivo é predizer a variável `ViolentCrimesPerPop`, que representa a taxa de crimes violentos por população.

O dataset foi obtido diretamente do repositório da UCI usando o pacote `ucimlrepo`

Foram removidas as colunas:
* `state`, `county`, `community`, `communityname` e `fold`.
Essas variáveis são identificadores ou metadados e não têm relevância preditiva para o modelo.

Tratamento de valores faltantes (`NaN`): <br/>
Os valores faltantes são representados por `"?"`. Assim, foi feita a substituição para `NaN`.
Depois foi feita a remoção de todas as colunas com valores faltantes, já que muitas delas apresentavam ausência significativa de dados,,o que poderia distorcer os resultados.

Separação das variáveis:
* `X`: variáveis explicativas (todas as colunas preditoras restantes)
* `y`: variável alvo (`ViolentCrimesPerPop`)

Divisão treino/teste (70% / 30%): Foi utilizado `train_test_split` com `random_state=42`.

Normalização dos dados:
Como os atributos possuem escalas muito diferentes, foi aplicada padronização via `StandardScaler`, transformando os dados para média 0 e desvio padrão 1.
Essa etapa é importante para evitar que variáveis com valores maiores dominem o modelo linear.

Modelo utilizado:

Regressão Linear. O modelo foi ajustado com os dados normalizados de treino.

Métricas utilizadas:

RMSE (Root Mean Squared Error): mede o erro médio quadrático, penalizando mais erros grandes. <br/>
MAE (Mean Absolute Error): mede o erro médio absoluto, mais robusto a outliers.


## Questão 2

Foi usado a base de dados HTRU2 (High Time Resolution Universe Survey).Essa base contém observações astronômicas usadas para distinguir pulsars reais (estrelas de nêutrons altamente magnetizadas que emitem pulsos de radiação) de pulsars falsos (ruído de rádio).

Cada instância é descrita por 8 atributos numéricos derivados de medições estatísticas de sinais de rádio. A variável alvo é binária (`0` = não pulsar, `1` = pulsar).
O principal desafio é o forte desbalanceamento de classes, pois há muito mais exemplos da classe 0 do que da classe 1.


Pré-processamento dos dados:
   * O dataset foi obtido via biblioteca `ucimlrepo`.
   * As variáveis foram separadas em:

     * `X`: atributos (features)
     * `y`: variável alvo (`class`)

Análise exploratória:
A inspeção inicial mostrou que a classe `0` representa cerca de 90% das amostras**, confirmando o desbalanceamento.
Foram usados graficos histogramas para observar a distribuição das features em relação às classes. Isso indicou que algumas variáveis possuem separabilidade parcial.

Padronização:
   * As variáveis foram escalonadas com `StandardScaler`, transformando-as para média 0 e desvio padrão 1.
   * Essa etapa é essencial no kNN, pois o algoritmo depende da distância Euclidiana, e variáveis em escalas diferentes poderiam dominar o cálculo.

Esquema de validação Holdout:

O experimento foi repetido 5 vezes para reduzir variação aleatória.
Em cada execução foram escolhidas 6000 amostras aleatórias para treino, mantendo a proporção das classes (`stratify=y`). O restante foi usado como conjunto de teste

Dentro do conjunto de treino (6000 amostras), foi feita uma divisão interna 50/50:

* 3000 amostras para subtreino.
* 3000 amostras para validação, usada para escolher o melhor valor de `k`.

Seleção do hiperparâmetro `k`

Foram testados 5 valores de k:
`k = {1, 3, 5, 7, 9}`

Para cada valor de k:

1. Treinou-se o modelo no subtreino.
2. Avaliou-se na validação.
3. Foram medidas as métricas:

   * Acurácia
   * Recall**
   * Precisão
   * Tempo de execução

O valor de `k` com melhor desempenho de validação (maior acurácia média) foi escolhido.

Avaliação final:

Após a escolha do melhor `k`, o modelo foi re-treinado com todas as 6000 amostras de treino e avaliado sobre o conjunto de teste.
Essa etapa foi repetida 5 vezes (com diferentes divisões aleatórias), e foram registradas as métricas médias finais.

# Questão 3

A base foi originalmente construída para auxiliar na priorização de matrículas em creches, a partir de diversas variáveis categóricas sobre condições familiares, financeiras e sociais.

A tarefa é classificar o grau de prioridade de matrícula, com base em atributos como:

A atividade propõe:

1. Construir uma árvore de decisão com dois níveis de decisão, usando o Ganho de Informação (entropia) como critério.
2. Avaliar a acurácia do modelo nos dados de teste.
3. Extrair as regras de decisão resultantes da árvore construída.

Coleta e análise dos dados:

Os dados foram carregados automaticamente usando a função `fetch_ucirepo(id=76)` da biblioteca `ucimlrepo`.
O dataset contém apenas variáveis categóricas, incluindo a variável alvo (`class`), que representa a prioridade de matrícula.

Pré-processamento:

Como todas as variáveis são categóricas, foi necessário realizar a codificação (encoding) para que o modelo pudesse interpretá-las numericamente.

* Foi utilizado o **LabelEncoder** do `sklearn`, que converte cada categoria em um valor numérico inteiro.
* O mesmo processo foi aplicado tanto às **features** quanto ao **target**.

2.3 Análise de correlação

Mesmo sendo dados originalmente categóricos, após a codificação foi possível gerar uma matriz de correlação entre as variáveis e o alvo, usando o coeficiente de correlação de Pearson.
A visualização foi feita
com a biblioteca Seaborn, e indicou que a variável `health` apresentou a maior correlação com o target, sugerindo forte influência na decisão final do modelo.

Divisão dos dados:

O conjunto de dados foi dividido em:
* 10.000 amostras para treinamento, selecionadas aleatoriamente.
* O restante foi usado para teste e avaliação do modelo.

Construção da árvore:

Para atender à os requisitos da questão (apenas dois níveis de decisão), o parâmetro `max_depth` foi fixado em 2.
Além disso, foi usado o **critério “entropy”**, que utiliza o Ganho de Informação para selecionar os melhores atributos em cada nó.

A árvore foi visualizada com `plot_tree`, exibindo as divisões de decisão, classes e pureza de cada nó.