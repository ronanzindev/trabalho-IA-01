# Pergunta
Como pode ser usada uma árvore (de regressão ou de decisão) para avaliar uma amostra
quando ela possui uma ou mais variáveis faltantes?
# Resposta
Quando uma amostra possui valores faltantes, diferentes algoritmos de árvore tratam o problema de maneiras distintas. Em versões antigas, como o ID3, os valores ausentes eram simplesmente ignorados ou tratados como uma nova categoria, o que não é ideal.
Modelos mais avançados, como o C4.5 e o CART, usam estratégias mais sofisticadas: podem distribuir as instâncias com valores faltantes entre os ramos com pesos proporcionais ao número de exemplos em cada nó, ou usar divisões substitutas (surrogate splits) — ou seja, outras variáveis correlacionadas que imitam o comportamento da variável ausente.
Assim, mesmo com dados incompletos, a árvore consegue avaliar a amostra de forma consistente, reduzindo a perda de informação e mantendo a precisão do modelo.