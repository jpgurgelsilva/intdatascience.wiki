A escolha do método a ser utilizado em uma análise depende da natureza do problema que se deseja abordar. Existem basicamente duas classes de métodos/problemas: 

1. Métodos Descritivos buscam encontrar padrões nos dados, como atributos que caracterizam certas classes de objetos ou conjuntos de objetos com propriedades semelhantes e operam diretamente nas informações contidas nos atributos dos dados, não demandando um conjunto de controle que indique, para um subconjunto dos dados, a "resposta" procurada. Ex:

1.1. Técnicas de agrupamento

1.2. Regras de associação

1.3. Mineração de atributos frequentes

(!) O fato de não demandarem um conjunto de “respostas’’ esperadas caracteriza os métodos descritivos como não supervisionado.

2. Métodos preditivos buscam definir modelos capazes de realizar predições a partir de informações contidas nos atributos, ou seja, demandam um conjunto de 
dados de treinamento. O caracterizando, assim, como um método supervisionado. Ex:

2.1. Modelos lineares

2.2. Máquinas de vetores de suporte

2.3. Florestas randômicas

(!) A qualidade do modelo gerado depende de dois fatores: adequação do modelo para representar os dados e qualidade dos dados de treinamento. Dados de treinamento ruidosos ou de baixa representatividade tendem a produzir modelos ruins. 

(!) Aumentar a complexidade do modelo para melhor se ajustar aos dados de treinamento pode originar um problema conhecido como overfitting, em que o modelo representa bem os dados de treinamento, mas não necessariamente o conjunto de dados reais.

**Técnicas para tratamento e transformação de dados**

Para o tratamento de dados faltantes existem basicamente duas ações: (a) ignorar as instâncias quando sua porcentagem não é grande se comparada ao conjunto total dos dados e (b) estimar o valor dos dados faltantes é a abordagem típica em problemas reais e depende do tipo de dado.

(!) O tratamento de dados faltantes pode introduzir mudanças estatísticas significativas nos dados, podendo interferir na geração de modelos e, consequentemente, na análise dos resultados.

A definição do que é uma informação discrepante, conhecida como outlier, depende do problema e da própria distribuição dos dados. Assumindo que os dados seguem uma distribuição normal, o método Z-value permite identificar outliers no contexto univariado.

![Método Z-value univariado](https://i.imgur.com/3qjzpej.png)

A transformações de atributos como agregação, categorização e geração de novos atributos são extremamente úteis. Tais transformações impactam no número de objetos e de atributos contidos no conjunto de dados. 

(!) Existem, contudo, transformações que não afetam o número de objetos e atributos, mas que são indispensáveis para o bom desempenho de métodos descritivos e preditivos, como: escala, normalização e padronização. Transformações de escala, normalização e padronização evitam que o agrupamento de dados privilegiem certos atributos em detrimento de outros.

![Escala, normalização e padronização](https://i.imgur.com/nA8v6x4.png)

A Análise de Componentes Principais (PCA) permite reduzir a dimensão (número de atributos) dos dados criando novos atributos cujo conteúdo corresponde aos coeficientes associados às direções de maior variabilidade (direções principais). A técnica PCA busca encontrar um conjunto de vetores-base que estejam alinhados com as direções de maior variação dos dados. Essa nova representação possibilita:

1. A representação dos dados com um conjunto menor de atributos, pois os coeficientes próximos de zero podem ser desconsiderados;  
2. A visualização dos dados a partir das duas direções principais (maior variação dos dados)
3. A utilização dos coeficientes associados às direções principais como atributos no lugar dos atributos originais.

Tais atributos, contudo, não possuem um significado semântico, sendo de difícil interpretação. Cada instância (ou objeto) pode ser considerada um ponto cujas coordenadas são dadas pelos valores dos atributos. Nesta forma de representação, assumimos um modelo matemático em que os valores dos atributos são interpretados como coordenadas cartesianas.

![PCA](https://i.imgur.com/92TsZ9r.png)

**Técnicas de Agrupamento**

Técnicas de agrupamento (clustering) buscam encontrar grupos de objetos similares em um conjunto de dados. Uma questão natural nesse contexto é como definir similaridade entre objetos. Não existe uma resposta imediata para tal questão, pois a similaridade depende tanto do problema como da natureza dos dados.

a. Para dados tabelados e multivariados pode-se medir a distância euclidiana das instâncias
b. Para séries temporais pode-se medir a distância a partir do algoritmo Dynamic time warping (DTW)
c. Para texto pode-se medir o grau de similaridade a partir da distância Levenshtein 

Definida a métrica de similaridade entre os elementos, define-se a técnica para o agrupamento dos elementos mais semelhantes.

1. O método Kmeans parte dos centroides e de uma quantidade definida  de grupos para agrupar as instâncias por proximidade em um espaço cartesiano. Todavia, para definir os centroides e o número de grupos, repete-se um processo de calcular o centroides assumindo uma dada quantidade de grupos para então recalcular a quantidade de grupos a partir dos novos centroides, isto até estabilizar a mudança de grupos. 

![Kmeans](https://i.imgur.com/j2iMAQv.png)

(!) O método Kmeans pode ser de difícil adaptação para dados não cartesianos, como séries temporais, embora existam versões que utilizam somente a função de similaridade, e, tende a encontrar grupos contidos em regiões convexas do espaço. 

2. Já o método do Agrupamento hierárquico busca identificar grupos de objetos semelhantes utilizando estratégias de divisão sucessiva do conjunto de dados original até que algum critério aponte o momento de parada (particionamento), seguida do agrupamento sucessivo até que algum critério também indique a parada (agrupamento aglomerativo). Dado que o algoritmo calcula a distância entre pares de elementos, para determinar a similaridade entre diferentes grupos pode-se usar a menor ou a maior distância entre os elementos de cada conjuntos, bem como a distância média entre pares de elementos dos conjuntos. Por fim, o dendograma é a representação visual da hierarquia de grupos. 

![Agrupamento hierárquico](https://i.imgur.com/aVuWE6g.png)

(!) O Agrupamento hierárquico permite visualizar a construção dos grupos embora possa se tornar confuso quando muitos dados e tem maior custo de processamento. 

(!) A avaliação da qualidade do agrupamento pode ser feita a partir da comparação com dados supervisionados, randômicos ou com clusters obtidos a partir de outras técnicas resultando numa métrica de coesão. 

**Modelos de regressão**

Modelos matemáticos que se comportam aproximadamente como os dados supervisionados para prever resultados desconhecidos. A regressão linear parte da sua expressão algébrica (y = a * x + b) para calcular coeficiente de modo a minimizar o erro entre os modelos e os dados, a partir de métodos de otimização ou encontrando os mínimos quadrados. Assim os coeficientes de maior magnitude apontam a importância do atributo na predição do modelo.

![Regressão](https://i.imgur.com/K6ggqbF.png) 

A validação do modelo é feita através dos dados de treinamento, desejavelmente a partir de amostras randômicas (validação cruzada). O coeficiente de erro final é dados pela média dos coeficientes de cada amostra.

![Erro total](https://i.imgur.com/Nw5JX71.png)

(!) No calculo de regressão os atributos devem estar normalizados e sem outliers. Se a diferença entre o menor e maior valor de atributo (ou da variável de predição) é muito grande aplica-se a transformação de valores antes da regressão. Também, atributos altamente correlacionados não devem ser utilizados simultaneamente no modelo pois dificulta o cálculo dos coeficientes. 

(!) Técnicas como regressão Ridge e Lasso são utilizadas para aproximar coeficientes menos relevantes para próxima de zero a partir de termos re regularização, apesar do custo de computacional exigido. 


**Modelos de Classificação**

Modelos de classificação buscam encontrar um modelo matemático capaz de classificar objetos a partir de informações dos seus atributos.  Para que o modelo possa ser encontrado, faz-se necessária uma amostra de dados em que os valores dos atributos e os rótulos das classes sejam conhecidos. Esse fato torna os modelos de classificação de métodos supervisionados. Uma vez definido o modelo, a classe de qualquer objeto pode ser definida substituindo-se o valor dos atributos do objeto no modelo.

1. A técnica de Vizinhos mais próximos opera no espaço cartesiano ou em matrizes de distância. A partir dos dados e grupos de treinamento atribua-se um objeto desconhecido com a maior frequência de vizinhos mais próximos. 

![Vizinhos mais próximos](https://i.imgur.com/qNyPdys.png)

(!) É difícil determinar o número de vizinhos a ser considerado, bem como dificulta o modelo a presença de outliers e seu custo operacional pode não ser baixo. 

2. A técnica de Regressão logística parte da função logística divide o eixo X do espaço cartesiano em duas partes, em que um grupo fica na parte negativa com valores menores do que 0.5 e outro que fica na parte positiva com valores maiores do que 0.5. Dessa forma mede-se probabilidade de um dado objeto pertencer a uma destas classes. Como os objetos têm muitos atributos substitui-se a variável x da equação por uma equação linear. 

![Regressão logística](https://i.imgur.com/jkVx1ir.png)

3. A técnica Naive Bayes constrói um modelo de classificação a partir de duas hipóteses: a distribuição de probabilidade conjunta dos atributos e das classes é conhecida, e, os atributos são todos estatisticamente independentemente distribuídos. Conhecidas a probabilidade de cada uma das classes e as probabilidades condicionais de cada atributo dadas às classes, pode-se estimar a classe de um dado objeto como aquela com maior probabilidade de ocorrência. 

![Naive Bayes](https://i.imgur.com/q4vBBYU.png)

(!) A técnica Naive Bayes não considera a relação entre os atributos pois assume que são independentes e torna-se mais complexa quando os atributos são contínuos.

A técnicas de classificação podem ser avaliadas a partir do uso de matrizes de e confusão. Assim é avaliado quantos elementos foram classificados corretos. O classificador ideal é o que tem Sensitividade próxima de 01 (um) e a Taxa de Falso Positivo próximo de 0 (zero). 

4. De forma similar ao método de regressão logística, a técnica de Máquina de Vetor de Suporte (Support Vector Machine – SVM) busca encontrar um modelo linear (plano) que separe objetos distribuídos em duas classes (classificação binária). Muitos modelos lineares podem dividir os objetos em duas classe, porém a SVM encontra o modelo linear mais distante das duas classes a partir da definição de um subconjunto de objetos/vetores de suporte.

![SVM](https://i.imgur.com/mZxnpTT.png)

(!) A SVM possibilita ainda o uso dos kernels, mecanismo que permite o mapeamento de pontos de um modelo linear em dimensões mais elevadas.

5. Árvores de decisão particiona o espaço dos atributos de forma hierárquica com base nos dados de treinamento. A cada etapa, o particionamento é feito de modo que as regiões encontradas contenham objetos, na sua maioria, de uma mesma classe. Um novo ponto é classificado seguindo-se a hierarquia, assumindo-se o rótulo mais frequente da região a que ele pertence. Existem três fatores que precisam ser analisados em cada etapa da construção da árvore de decisão:

a. Qual atributo deve ser escolhido como particionador;  
b. Escolhido o atributo, que valor utilizar no particionamento e  
c. Quando parar o processo de particionamento. Uma estratégia possível utilizada por vários algoritmos é testar todas as divisões possíveis para todos os atributos, escolhendo aquela que melhor satisfaz algum critério de qualidade.

![Árvores de decisão](https://i.imgur.com/mwojEO7.png)

Um critério de qualidade bastante utilizado é o índice de Gini, que mede o quão pura é uma região do espaço. Índice de Gini igual ou mais próximo de zero indica que a região contém objetos pertencentes a apenas uma classe, sendo a mais pura possível.

Na prática, não se utiliza apenas uma árvore de decisão, mas sim um conjunto de árvores geradas a partir de conjuntos de treinamento e a partir de mecanismos de comitê:

a. O mecanismo de Bootstrap parte de um conjunto de dados de treinamento e gera outros conjuntos também de treinamento com amostras randômicas e reposição. Toma-se a decisão pela classificação mais frequente dentre todas as estas bases. 

b. Já o mecanismo de Floretas randômica retira de forma aleatória alguns atributos de cada construção de árvore minimizando o viés de atributos muito relevantes. 

c. O mecanismo Boosting associada a cada uma das árvores geradas um peso a partir da complexidade obtida, sendo a classificação final uma soma ponderada dos classificadores. 

(!) Técnicas baseadas em comitês podem ser utilizadas para fins preditivos. No caso, o valor predito é tomado como a média dos valores preditos pelo comitê. 