Uma vez que o método ou modelo tenha sido escolhido, precisamos saber o quão eficaz ele é. A eficácia do método está associada ao tipo de problema. Métodos descritivos são não supervisionados. Não possuem, portanto, dados de treinamento, demandando abordagens de avaliação diferentes das empregadas para métodos preditivos.

Para avaliar um método descritivo, precisamos definir uma métrica capaz de dizer o quão eficaz ele é. Em geral, a métrica é utilizada de forma comparativa – isto é, aplicam-se diferentes métodos ao mesmo dado e ao mesmo problema, comparando o resultado da métrica quando aplicada.

Já a eficácia de um método preditivo pode ser avaliada utilizando se o próprio conjunto de treinamento, isto é, pode-se dividir o conjunto de treinamento em duas partes: uma para ajustar o modelo e outra para medir o seu desempenho.

**Avaliando métodos descritivos**

Para que um método possa ser empregado, precisamos, primeiro, definir uma medida para similaridade entre objetos. Existem muitas medidas que podem ser empregadas, as quais dependem do tipo de dado e do problema de interesse.

Uma das medidas de desempenho para métodos de agrupamento é a soma da média das distâncias entre objetos de um grupo e o centroide do grupo. Aplicando a métrica em agrupamentos gerados por métodos distintos, comparamos os valores obtidos a fim de encontrar o de menor valor, sendo este o que aponta o melhor método para o problema.

![centroides](https://i.imgur.com/P1lmmYl.png)


**Avaliando métodos preditivos**

Métodos preditivos são supervisionados, portanto, possuem um conjunto de treinamento que pode ser utilizado também para avaliar a qualidade do modelo.

O modelo gerado pode apresentar overfitting. Não devem ser utilizados os mesmos dados para treinamento e avaliação do modelo. A avaliação de um método preditivo deve ser feita dividindo o dado de treinamento em duas partes:  uma de treinamento de fato e outra para avaliação do modelo. Em métodos supervisionados, os dados de treinamento são utilizados para teste, mas são divididos em treino e teste para contornar a questão do overfitting.

![overfitting](https://i.imgur.com/TbOco69.png)

**Avaliando modelos de classificação**

A partir da matriz de confusão, define-se um conjunto de medidas de qualidade. A matriz de confusão é um dos mecanismos mais utilizados para avaliar o desempenho de classificadores binários, isto é, classificadores que devem decidir entre duas classes e que podem ser interpretados como: positivo e negativo

Verdadeiro positivo (VP): número de objetos da classe positivo que são preditos pelo classificador como positivo.
Falso positivo (FP): número de objetos da classe negativo que são preditos pelo classificador como positivo.
Verdadeiro negativo (VN): número de objetos da classe negativo que são preditos pelo classificador como negativo. 
Falso negativo (FN): número de objetos da classe positivo que são preditos pelo classificador como negativo.

![Matriz de confusão](https://i.imgur.com/GMl0bLt.png)

A técnicas de classificação podem ser avaliadas a partir do uso de matrizes de e confusão. Assim é avaliado quantos elementos foram classificados corretos. O classificador ideal é o que tem Sensitividade próxima de 01 (um) e a Taxa de Falso Positivo próximo de 0 (zero). 