# 03 — Agregações e Agrupamentos em SQL

## 1. Introdução às Agregações

---------------------------

Em análises de dados, frequentemente precisamos transformar grandes volumes de registros em informações resumidas que facilitem a interpretação e a tomada de decisão.

Imagine uma tabela de vendas com milhares de registros. Cada linha representa uma venda individual, contendo informações como produto, cliente, data e valor.

Embora seja possível consultar cada venda individualmente, muitas perguntas de negócio exigem uma visão consolidada:

* Qual foi o faturamento total?

* Quantas vendas foram realizadas?

* Qual foi o valor médio das vendas?

* Qual produto apresentou o maior valor de venda?

* Quanto cada categoria faturou?

* Quantas vendas foram realizadas por mês?

Para responder a essas perguntas, utilizamos as **funções de agregação** e os **agrupamentos**.

### 1.1. O que são funções de agregação?

Funções de agregação são operações que recebem um conjunto de registros e retornam um único resultado, resumindo os valores de uma coluna ou de um conjunto de dados.

As principais funções são:

| Função    | Finalidade                            |
| --------- | ------------------------------------- |
| `COUNT()` | Contar registros ou valores não nulos |
| `SUM()`   | Somar valores                         |
| `AVG()`   | Calcular a média aritmética           |
| `MIN()`   | Identificar o menor valor             |
| `MAX()`   | Identificar o maior valor             |

Essas funções podem ser utilizadas diretamente em uma consulta ou combinadas com agrupamentos para produzir indicadores segmentados.

### 1.2. Agregações sem agrupamento

Quando utilizamos uma função de agregação sem `GROUP BY`, o SQL considera todos os registros que passaram pelos filtros da consulta como um único conjunto.

Exemplo:

    SELECT
        SUM(valor_venda) AS faturamento_total
    FROM vendas;

O resultado será uma única linha contendo a soma de todos os valores de venda.

Esse comportamento é útil quando queremos obter indicadores gerais, como faturamento total, quantidade de registros e ticket médio.

* * *

## 2. Principais Funções de Agregação

----------------------------------

### 2.1. COUNT() — Contagem de registros

A função `COUNT()` realiza a contagem de registros ou valores não nulos de uma coluna.

Existem duas aplicações principais:

**COUNT(*)**

Conta todas as linhas retornadas pela consulta, independentemente da existência de valores nulos nas colunas.


    SELECT
        COUNT(*) AS quantidade_vendas
    
    FROM vendas;

**COUNT(coluna)**

Conta apenas os registros em que a coluna especificada possui um valor diferente de `NULL`.


    SELECT
        COUNT(cliente_id) AS clientes_identificados
    
    FROM vendas;

Se houver registros sem identificação de cliente, eles não serão contabilizados nessa segunda consulta.

**COUNT(DISTINCT coluna)**

Conta a quantidade de valores únicos existentes em uma coluna, desconsiderando valores nulos.


    SELECT
        COUNT(DISTINCT cliente_id) AS clientes_unicos
    
    FROM vendas;

Essa aplicação é especialmente importante para indicadores de clientes únicos, produtos distintos, pedidos diferentes e outras métricas de cardinalidade.

**Diferença entre as aplicações:**

| Expressão                | O que contabiliza             |
| ------------------------ | ----------------------------- |
| `COUNT(*)`               | Todas as linhas               |
| `COUNT(coluna)`          | Valores não nulos da coluna   |
| `COUNT(DISTINCT coluna)` | Valores distintos e não nulos |

### 2.2. SUM() — Soma de valores

A função `SUM()` calcula a soma dos valores numéricos de uma coluna.


    SELECT
        SUM(valor_venda) AS faturamento_total
    
    FROM vendas;

É bastante utilizada para calcular indicadores financeiros e operacionais, como:

* Faturamento;

* Quantidade total vendida;

* Custo total;

* Despesas;

* Comissões;

* Quantidade de produtos movimentados.

**Comportamento com NULL:**

A função ignora valores nulos durante a soma. Entretanto, se todos os valores considerados forem nulos, o resultado será `NULL`, e não zero.

### 2.3. AVG() — Média aritmética

A função `AVG()` calcula a média aritmética dos valores numéricos de uma coluna.

Sua lógica consiste em somar os valores não nulos e dividir o resultado pela quantidade de valores não nulos.


    SELECT
        AVG(valor_venda) AS ticket_medio
    
    FROM vendas;

Matematicamente:

**Média = Soma dos valores / Quantidade de valores considerados**

Assim como `SUM()`, a função desconsidera valores nulos.

**Atenção:** a média simples não necessariamente representa uma média ponderada.

Por exemplo, ao calcular o preço médio de produtos, cada registro possui o mesmo peso na média, independentemente da quantidade vendida.

Se o objetivo for calcular o preço médio efetivamente praticado considerando o volume comercializado, pode ser necessário utilizar:


    SELECT
        SUM(preco * quantidade)/ SUM(quantidade) AS preco_medio_ponderado
    
    FROM vendas;

Nesse caso, cada preço é ponderado pela quantidade correspondente.

### 2.4. MIN() — Menor valor

A função `MIN()` identifica o menor valor existente em uma coluna.


    SELECT
        MIN(valor_venda) AS menor_venda
    
    FROM vendas;

Pode ser utilizada para identificar:

* Menor preço;

* Menor valor de venda;

* Primeira data registrada;

* Menor quantidade;

* Menor indicador de desempenho.

A função ignora valores nulos.

### 2.5. MAX() — Maior valor

A função `MAX()` identifica o maior valor existente em uma coluna.


    SELECT
        MAX(valor_venda) AS maior_venda
    
    FROM vendas;

Suas aplicações incluem:

* Maior venda;

* Maior preço;

* Última data registrada;

* Maior quantidade comercializada;

* Melhor resultado de determinado indicador.

Assim como `MIN()`, ignora valores nulos.

* * *

## 3. GROUP BY — Agrupamento de Dados

----------------------------------

A cláusula `GROUP BY` permite dividir os registros de uma tabela em grupos de acordo com os valores de uma ou mais colunas.

Após a criação dos grupos, as funções de agregação são executadas individualmente para cada conjunto.

Dessa maneira, em vez de obter um único indicador geral, podemos obter indicadores segmentados.

### 3.1. Agrupamento por uma coluna

Imagine uma tabela de vendas com as seguintes informações:

| Venda | Categoria   | Valor |
| ----- | ----------- | ----- |
| 1     | Eletrônicos | 1500  |
| 2     | Móveis      | 800   |
| 3     | Eletrônicos | 2000  |
| 4     | Vestuário   | 300   |
| 5     | Móveis      | 1200  |

Se quisermos descobrir o faturamento de cada categoria, utilizamos:


    SELECT
        categoria,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    GROUP BY categoria;

Resultado:

| Categoria   | Faturamento |
| ----------- | ----------- |
| Eletrônicos | 3500        |
| Móveis      | 2000        |
| Vestuário   | 300         |

O SQL identifica os valores distintos de categoria, cria um grupo para cada um e calcula a soma dos valores correspondentes.

### 3.2. Regras importantes do GROUP BY

Quando utilizamos `GROUP BY`, precisamos observar algumas regras:

1. Toda coluna presente no `SELECT` que não esteja dentro de uma função de agregação deve fazer parte do `GROUP BY`.

2. As funções de agregação são calculadas individualmente para cada grupo.

3. Os agrupamentos não garantem uma ordenação específica do resultado. Para ordenar, utilizamos `ORDER BY`.

4. O agrupamento não altera a tabela original. Ele apenas modifica a forma como os dados são apresentados na consulta.

Exemplo incorreto:


    SELECT
        categoria,
        produto,
        SUM(valor)
    
    FROM vendas
    
    GROUP BY categoria;

O problema é que `produto` não está agrupado nem possui uma função de agregação aplicada.

Se uma categoria possuir diversos produtos, o SQL não terá uma regra definida para escolher qual produto apresentar.

Uma alternativa seria incluir o produto no agrupamento:


    SELECT
        categoria,
        produto,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    GROUP BY categoria, produto;

Agora, o resultado será segmentado por categoria e produto.

* * *

## 4. Agrupamentos por Múltiplas Colunas

-------------------------------------

O `GROUP BY` permite utilizar mais de uma coluna para definir a granularidade dos grupos.

Isso possibilita análises mais detalhadas, combinando diferentes dimensões.

### 4.1. Agrupamento por categoria e produto

    SELECT
        categoria,
        produto,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    GROUP BY categoria, produto;

Nesse exemplo, cada combinação única de categoria e produto representa um grupo.

Se um produto aparecer em diferentes categorias, ele será contabilizado separadamente em cada combinação.

### 4.2. Agrupamento por período

Também podemos agrupar registros por ano, mês ou outras dimensões temporais.

A extração de componentes de datas depende das funções disponíveis no banco de dados, que serão detalhadas na pasta 05 — Funções SQL e Manipulação de Dados.

Exemplo conceitual:


    SELECT
        ano,
        mes,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    GROUP BY ano, mes;

O resultado permite acompanhar o faturamento mensal, identificando tendências, sazonalidades e variações de desempenho.

### 4.3. Granularidade dos agrupamentos

Um conceito fundamental para trabalhar com `GROUP BY` é a **granularidade**.

Granularidade representa o nível de detalhamento dos dados.

Quanto maior a quantidade de dimensões utilizadas no agrupamento, mais detalhado será o resultado.

Exemplo:

| Agrupamento               | Granularidade                                        |
| ------------------------- | ---------------------------------------------------- |
| Categoria                 | Uma linha por categoria                              |
| Categoria + Produto       | Uma linha por combinação de categoria e produto      |
| Categoria + Produto + Mês | Uma linha por combinação de categoria, produto e mês |

A escolha da granularidade depende diretamente da pergunta de negócio que queremos responder.

Um erro comum é agrupar dados em um nível diferente daquele necessário para a análise, produzindo indicadores que parecem corretos, mas não representam o resultado esperado.

* * *

## 5. HAVING — Filtragem de Grupos

-------------------------------

A cláusula `HAVING` permite filtrar os resultados de um agrupamento utilizando condições que envolvem grupos e funções de agregação.

Sua principal diferença em relação ao `WHERE` está no momento e no nível em que a filtragem acontece.

* `WHERE`: filtra registros individuais antes do agrupamento.

* `HAVING`: filtra os grupos depois da agregação.

### 5.1. Utilizando HAVING

Imagine que queremos identificar apenas as categorias cujo faturamento total seja superior a R$ 10.000.


    SELECT
        categoria,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    GROUP BY categoria
    
    HAVING SUM(valor) > 10000;

Primeiro, o SQL agrupa os registros por categoria e calcula o faturamento de cada uma.

Depois, o `HAVING` mantém apenas os grupos que atendem à condição estabelecida.

### 5.2. Diferença entre WHERE e HAVING

Considere a seguinte consulta:


    SELECT
        categoria,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    WHERE status = 'Concluído'
    
    GROUP BY categoria
    
    HAVING SUM(valor) > 10000;

A consulta executa duas filtragens distintas:

1. `WHERE`: considera apenas vendas com status concluído.

2. `GROUP BY`: agrupa as vendas restantes por categoria.

3. `HAVING`: mantém somente as categorias cujo faturamento supera R$ 10.000.

Essa combinação é bastante comum em análises de negócio.

### 5.3. Comparação prática

| Característica           | WHERE                 | HAVING                       |
| ------------------------ | --------------------- | ---------------------------- |
| Nível de atuação         | Registros individuais | Grupos                       |
| Momento lógico           | Antes do agrupamento  | Depois do agrupamento        |
| Utilização de agregações | Não diretamente       | Sim                          |
| Finalidade               | Filtrar registros     | Filtrar resultados agregados |

**Observação:** o `HAVING` também pode ser utilizado sem `GROUP BY`, quando a consulta trabalha com um único grupo agregado.

* * *

## 6. DISTINCT — Eliminação de Duplicidades

----------------------------------------

A cláusula `DISTINCT` permite retornar apenas combinações únicas de valores, eliminando duplicidades do resultado.

É especialmente útil quando precisamos identificar categorias existentes, produtos diferentes ou outras informações sem repetição.

### 6.1. DISTINCT em uma coluna

    SELECT DISTINCT
        categoria
    
    FROM produtos;

Se a tabela possuir centenas de produtos distribuídos em cinco categorias, o resultado apresentará apenas essas cinco categorias.

### 6.2. DISTINCT em múltiplas colunas

Também podemos utilizar `DISTINCT` em mais de uma coluna.


    SELECT DISTINCT
        categoria,
        fornecedor
    
    FROM produtos;

Nesse caso, o SQL considera a combinação entre categoria e fornecedor.

Isso significa que:

* Uma mesma categoria pode aparecer várias vezes se estiver associada a fornecedores diferentes.

* Um mesmo fornecedor pode aparecer várias vezes se estiver associado a categorias diferentes.

* Somente combinações exatamente iguais serão eliminadas.

### 6.3. DISTINCT combinado com COUNT()

Uma aplicação bastante comum é calcular a quantidade de elementos únicos.


    SELECT
        COUNT(DISTINCT cliente_id) AS clientes_unicos
    
    FROM vendas;

Essa consulta contabiliza quantos clientes diferentes realizaram compras, independentemente da quantidade de vendas realizadas por cada um.

### 6.4. Diferença entre DISTINCT e GROUP BY

Embora possam produzir resultados semelhantes em determinadas consultas, seus objetivos são diferentes.

**DISTINCT:**

Remove duplicidades do resultado.


    SELECT DISTINCT
        categoria
    
    FROM produtos;

**GROUP BY:**

Agrupa registros, permitindo realizar cálculos sobre cada grupo.


    SELECT
        categoria,
        COUNT(*) AS quantidade_produtos
    
    FROM produtos
    
    GROUP BY categoria;

Portanto, `DISTINCT` é utilizado principalmente para identificar valores únicos, enquanto `GROUP BY` é utilizado para construir análises agregadas.

* * *

## 7. Combinação de Funções de Agregação

-------------------------------------

As funções de agregação podem ser utilizadas simultaneamente para construir diferentes indicadores em uma única consulta.

Isso evita a necessidade de executar diversas consultas separadas para obter métricas relacionadas.

### 7.1. Múltiplas agregações

    SELECT
        categoria,
        COUNT(*) AS quantidade_vendas,
        SUM(valor) AS faturamento,
        AVG(valor) AS ticket_medio,
        MIN(valor) AS menor_venda,
        MAX(valor) AS maior_venda
    
    FROM vendas
    
    GROUP BY categoria;

Essa consulta retorna, para cada categoria:

* Quantidade de vendas;

* Faturamento total;

* Valor médio das vendas;

* Menor venda;

* Maior venda.

É uma estrutura bastante utilizada na construção de relatórios gerenciais e indicadores de desempenho.

### 7.2. Agregações com filtros

Podemos combinar filtros de registros e agrupamentos para responder perguntas mais específicas.


    SELECT
        categoria,
        COUNT(*) AS quantidade_vendas,
        SUM(valor) AS faturamento
    
    FROM vendas
    
    WHERE status = 'Concluído'
    
    GROUP BY categoria
    
    HAVING SUM(valor) > 5000
    
    ORDER BY faturamento DESC;

A consulta:

1. Seleciona apenas vendas concluídas.

2. Agrupa os registros por categoria.

3. Calcula a quantidade e o faturamento.

4. Mantém categorias com faturamento superior a R$ 5.000.

5. Ordena os resultados pelo faturamento, do maior para o menor.

* * *

## 8. Ordem Lógica de Execução de uma Consulta SQL

-----------------------------------------------

Para compreender corretamente o funcionamento das agregações, é importante conhecer a ordem lógica em que os principais componentes de uma consulta são processados.

Embora a escrita de uma consulta comece com `SELECT`, essa não é a primeira etapa de execução lógica.

A ordem geral é:

| Ordem | Cláusula | Responsabilidade                            |
| ----- | -------- | ------------------------------------------- |
| 1     | FROM     | Identifica a origem dos dados               |
| 2     | WHERE    | Filtra os registros                         |
| 3     | GROUP BY | Agrupa os registros                         |
| 4     | HAVING   | Filtra os grupos                            |
| 5     | SELECT   | Define os resultados apresentados           |
| 6     | DISTINCT | Remove duplicidades do resultado            |
| 7     | ORDER BY | Ordena os resultados                        |
| 8     | LIMIT    | Restringe a quantidade de linhas retornadas |

Essa ordem é conceitual e pode apresentar particularidades conforme o banco de dados e os recursos utilizados.

### 8.1. Por que essa ordem é importante?

Ela explica algumas situações comuns:

* Não podemos utilizar diretamente uma função de agregação no `WHERE`, pois a agregação ainda não foi realizada.

* O `HAVING` consegue filtrar resultados agregados porque é aplicado após o agrupamento.

* O `ORDER BY` pode ordenar os resultados utilizando aliases definidos no `SELECT`, conforme o banco de dados.

* O `LIMIT` restringe o resultado final, não a quantidade de registros considerada inicialmente pelas agregações.

* * *

## 9. Cuidados e Boas Práticas com Agregações

------------------------------------------

A utilização incorreta de funções de agregação pode produzir indicadores inconsistentes, mesmo quando a consulta apresenta resultados aparentemente válidos.

Alguns cuidados são especialmente importantes.

### 9.1. Atenção aos valores NULL

As funções `SUM()`, `AVG()`, `MIN()` e `MAX()` ignoram valores nulos.

Já `COUNT(*)` contabiliza todas as linhas, enquanto `COUNT(coluna)` considera somente os valores não nulos.

É importante entender essas diferenças antes de interpretar os resultados.

### 9.2. Cuidado com a granularidade

Sempre identifique qual é o nível de detalhamento desejado antes de definir o `GROUP BY`.

Um agrupamento inadequado pode:

* Consolidar informações que deveriam permanecer separadas;

* Fragmentar indicadores que deveriam ser consolidados;

* Produzir resultados incompatíveis com a análise de negócio.

### 9.3. Cuidado com contagens duplicadas

Quando uma tabela possui múltiplos registros para uma mesma entidade, `COUNT(*)` contabiliza cada registro, e não necessariamente cada entidade.

Se o objetivo for contar clientes únicos, por exemplo, utilize:
    COUNT(DISTINCT cliente_id)

A definição do que está sendo contado é tão importante quanto a própria função utilizada.

### 9.4. Atenção às operações com JOIN

Relacionamentos entre tabelas podem multiplicar registros quando existem múltiplas correspondências.

Isso pode distorcer agregações, especialmente `SUM()` e `COUNT()`.

Antes de agregar dados provenientes de diferentes tabelas, é fundamental compreender a cardinalidade dos relacionamentos.

Esse assunto será aprofundado na pasta 04 — Relacionamentos e JOINs.

### 9.5. Não confunda média de médias com média geral

Considere dois grupos:

* Grupo A: 10 registros, média de 100.

* Grupo B: 90 registros, média de 200.

A média simples entre as duas médias seria 150, mas a média geral dos 100 registros seria 190.

Portanto, quando os grupos possuem quantidades diferentes de observações, não devemos calcular a média geral simplesmente tirando a média das médias dos grupos.

Sempre que possível, calcule a média diretamente sobre os registros originais ou utilize uma ponderação adequada.

* * *

## 10. Aplicações em Business Intelligence

---------------------------------------

As funções de agregação e os agrupamentos são fundamentais para transformar dados operacionais em indicadores gerenciais.

Em ferramentas de BI, como Power BI, Tableau e outras soluções de visualização, os dados frequentemente são apresentados de maneira agregada.

O SQL permite preparar essas informações antes de encaminhá-las para a camada de visualização.

### 10.1. Indicadores de negócio

Alguns exemplos de métricas construídas utilizando agregações:

| Indicador              | Operação SQL                 |
| ---------------------- | ---------------------------- |
| Faturamento total      | `SUM(valor)`                 |
| Quantidade de vendas   | `COUNT(*)`                   |
| Clientes únicos        | `COUNT(DISTINCT cliente_id)` |
| Ticket médio           | `AVG(valor)`                 |
| Maior venda            | `MAX(valor)`                 |
| Menor venda            | `MIN(valor)`                 |
| Quantidade de produtos | `COUNT(*)`                   |
| Preço médio            | `AVG(preco)`                 |

### 10.2. Preparação de dados para gráficos

Os resultados agregados podem alimentar diferentes visualizações:

| Análise                                    | Visualização recomendada     |
| ------------------------------------------ | ---------------------------- |
| Faturamento por categoria                  | Gráfico de colunas ou barras |
| Evolução mensal do faturamento             | Gráfico de linhas            |
| Participação das categorias no faturamento | Gráfico de rosca ou barras   |
| Quantidade de vendas por região            | Gráfico de barras ou mapa    |
| Ticket médio por segmento                  | Gráfico de colunas           |
| Comparação entre indicadores               | Gráfico combinado            |

A escolha do gráfico deve considerar o tipo de informação e a pergunta que se deseja responder.

### 10.3. Aplicação em dashboards

Uma consulta SQL pode consolidar informações em diferentes dimensões, permitindo que ferramentas de BI apresentem:

* Indicadores gerais;

* Comparativos entre categorias;

* Evolução temporal;

* Distribuição de vendas;

* Desempenho de produtos;

* Indicadores de clientes.

O agrupamento define a granularidade dos dados que serão disponibilizados para a visualização.

Por isso, é importante estruturar as consultas considerando tanto a necessidade analítica quanto a finalidade do dashboard.

* * *

## 11. Resumo das Principais Estruturas

------------------------------------

| Recurso           | Finalidade                                  |
| ----------------- | ------------------------------------------- |
| `COUNT()`         | Contar registros ou valores não nulos       |
| `COUNT(DISTINCT)` | Contar elementos únicos                     |
| `SUM()`           | Somar valores                               |
| `AVG()`           | Calcular médias                             |
| `MIN()`           | Identificar o menor valor                   |
| `MAX()`           | Identificar o maior valor                   |
| `GROUP BY`        | Agrupar registros por uma ou mais dimensões |
| `HAVING`          | Filtrar grupos utilizando condições         |
| `DISTINCT`        | Eliminar duplicidades do resultado          |

### Estrutura geral de uma consulta agregada

    SELECT
        coluna_grupo,
        COUNT(*) AS quantidade,
        SUM(coluna_valor) AS total,
        AVG(coluna_valor) AS media,
        MIN(coluna_valor) AS minimo,
        MAX(coluna_valor) AS maximo
    
    FROM tabela
    
    WHERE condicao_registros
    
    GROUP BY coluna_grupo
    
    HAVING condicao_agregacao
    
    ORDER BY total DESC
    
    LIMIT 10;

Essa estrutura reúne os principais recursos apresentados nesta seção e serve como referência para consultas analíticas.

* * *

## 12. Conclusão

-------------

As agregações e os agrupamentos representam uma das bases mais importantes da análise de dados com SQL.

Enquanto consultas simples permitem visualizar e filtrar registros individuais, as funções de agregação possibilitam transformar esses registros em indicadores e métricas relevantes para o negócio.

O domínio desses recursos permite responder perguntas analíticas com maior eficiência, construir relatórios consolidados e preparar bases para dashboards e outras ferramentas de Business Intelligence.

Os principais conceitos que devem estar consolidados ao final deste conteúdo são:

* Compreender a diferença entre registros individuais e dados agregados.

* Dominar as funções `COUNT()`, `SUM()`, `AVG()`, `MIN()` e `MAX()`.

* Utilizar `GROUP BY` para construir agrupamentos.

* Entender a granularidade das análises.

* Diferenciar `WHERE` de `HAVING`.

* Utilizar `DISTINCT` para identificar valores únicos.

* Combinar diferentes funções de agregação em uma mesma consulta.

* Reconhecer possíveis distorções causadas por valores nulos, duplicidades e relacionamentos entre tabelas.

* Preparar informações agregadas para análises e dashboards de BI.
