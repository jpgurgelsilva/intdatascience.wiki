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



