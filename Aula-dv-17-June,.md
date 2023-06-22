Resumo: Foi a falar maioritariamente da redução da dimensionalidade de dados. Depois o prof mostrou no R o código que tem disponibilizado no moodle, e lá está, a ficha depois era para fazer em casa mas fui confirmar e ainda nao está lá 


Se 2 variáveis estão altamente correlacionadas, então uma poderá ser descartada. Mas deverá ser visto caso a caso, até porque uma variável pode estar correlacionada com outra, e depois com outra ainda.
As correlações, no entanto, dizem muito pouco. Às vezes as coordenadas dos pontos alteram e os valores de correlação praticamente não alteram. 

Várias formas para fazer imputação de dados
K nearest neighbour – vizinhos mais próximos num espaço multidimensional (não na tabela, no gráfico)
Função ‘approx’ faz interpolação linear

na.interp = quando na nossa lista de valores temos “NA”, o R reconhece como missing values, e para imputar dados para esses missing values, podemos usar esta função e o R faz a substituição dos valores em falta em valores.

DIMENSIONALIDADE – Redução da Dimensionalidade
1, 2, 3 dimensões podemos ainda visualizar, sendo cada vez mais difícil/impossível visualizar com o aumento do número dimensões. 
O que se faz: reduzir o número de dimensões preservando ao máximo a informação original dos dados

Quanto menos dimensões tiver, mais possível é que os indivíduos sejam mais semelhantes (se juntem num espaço), quanto mais dimensões, mais as diferenças tendem a aparecer (se fossemos caracterizar a turma, em género havia grandes agrupamentos, na altura começavam a separar, cabelo ainda mais etc)

PCA bi-plots
Para criar um bi-plot utilizando o ggplot2: vamos usar o ggplot2-based biplot, que não está disponível no repositório CRAN, então temos de instalar primeiro a partir do github. O ggplot não faz diretamente (código disponibilizado já inclui isso)
dummy_cols permite criar diferentes colunas com base numa coluna original

Matriz distâncias – permite eliminar uma variável nominal inicial passo a ter uma variável numérica ordinal

Multidimensional scaling – podemos usar para visualizar distâncias entre objetos.