No contexto da Ciência de Dados, os processos de extração e geração de conhecimento são tipicamente executados com base no seguinte conjunto de etapas: 

1. Preparação dos dados
2. Exploração dos dados
3. Escolha do modelo
4. Ajuste do modelo
5. Avaliação e uso do modelo

Preparação dos dados

Dados estruturados são aqueles organizados em um formato de fácil tratamento computacional, como planilhas e matrizes, enquanto dados não estruturados são aqueles fornecidos como um aglomerado de informações que precisam ser organizadas para que possam ser processadas computacionalmente. O tipo de dado determina que operações podem ser empregadas sobre ele.

1. Dados nominais referem-se a a variáveis que contém rótulos ou nomes usados
para identificar um elemento.

Ex: nome, gênero, raça.

2. Dados ordinais referem-se a variáveis com propriedades de dados nominais cuja a ordem ou classificação é importante.

Ex: grau de satisfação com o emprego, escolaridade, status socioeconômico.

3. Dados intervalares referem-se a variáveis com propriedades de dados ordinais em que não há ponto nulo natural, ou seja, em que o ponto zero é arbitrário.

Ex: altitude, QI, temperatura.

O processo de Sanitização de Dados consiste em:

1. A transformação de atributos cria novos atributos, que melhor caracterizem os fenômenos e as propriedades dos dados a partir do seu agrupamento e categorização, viabilizando a identificação de propriedades particulares de grupos de instâncias e a análise de fenômenos sazonais. 

2. A checagem de consistência de atributos redundantes atua sob informações correlatas (Ex: IML, altura e peso). A checagem de dados inconsistentes busca atributos fora do esperado a partir da compreensão mínima e prévia do fenômeno. E, a checagem e o tratamento de dados faltantes depende do tipo de dado e das sua quantidade.

Dados de alta qualidade precisam passar por um conjunto de critérios:

1. Validade: O grau em que as medidas estão em conformidade com as regras de negócios ou restrições definidas
2. Exatidão: O grau de conformidade de uma medida com um padrão ou valor verdadeiro.
3. Completude: o grau em que todas as medidas necessárias são conhecidas. 
4. Consistência: o grau em que um conjunto de medidas é equivalente em todos os sistemas
5. Uniformidade: o grau em que as medidas de um conjunto de dados são especificadas usando as mesmas unidades de medida em todos os sistemas

Técnicas para tratamento e transformação de dados

1. Para o tratamento de dados faltantes existem basicamente duas ações: (a) ignorar as instâncias quando sua porcentagem não é grande se comparada ao conjunto total dos dados e (b) estimar o valor dos dados faltantes é a abordagem típica em problemas reais e depende do tipo de dado.

(!) O tratamento de dados faltantes pode introduzir mudanças estatísticas significativas nos dados, podendo interferir na geração de modelos e, consequentemente, na análise dos resultados.

2. A definição do que é uma informação discrepante, conhecida como outlier, depende do problema e da própria distribuição dos dados. Assumindo que os dados seguem uma distribuição normal, o método Z-value permite identificar outliers no contexto univariado.

![Método Z-value univariado](https://i.imgur.com/3qjzpej.png)

3. A transformações de atributos como agregação, categorização e geração de novos atributos são extremamente úteis. Tais transformações impactam no número de objetos e de atributos contidos no conjunto de dados. 

(a) Existem, contudo, transformações que não afetam o número de objetos e atributos, mas que são indispensáveis para o bom desempenho de métodos descritivos e preditivos, como: escala, normalização e padronização. Transformações de escala, normalização e padronização evitam que o agrupamento de dados privilegiem certos atributos em detrimento de outros.

![Escala, normalização e padronização](https://i.imgur.com/nA8v6x4.png)

(b) A Análise de Componentes Principais (PCA) permite reduzir a dimensão (número de atributos) dos dados criando novos atributos cujo conteúdo corresponde aos coeficientes associados às direções de maior variabilidade (direções principais). A técnica PCA busca encontrar um conjunto de vetores-base que estejam alinhados com as direções de maior variação dos dados. Essa nova representação possibilita:

1. A representação dos dados com um conjunto menor de atributos, pois os coeficientes próximos de zero podem ser desconsiderados;  
2. A visualização dos dados a partir das duas direções principais (maior variação dos dados)
3. A utilização dos coeficientes associados às direções principais como atributos no lugar dos atributos originais.

Tais atributos, contudo, não possuem um significado semântico, sendo de difícil interpretação. Cada instância (ou objeto) pode ser considerada um ponto cujas coordenadas são dadas pelos valores dos atributos. Nesta forma de representação, assumimos um modelo matemático em que os valores dos atributos são interpretados como coordenadas cartesianas.

![PCA](https://imgur.com/31e24937-aa3f-414f-847e-30ca4a9b0cf7)


