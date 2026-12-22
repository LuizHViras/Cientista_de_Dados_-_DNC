04 - Relacionamento entre Tabelas
=================================

## 1. Introdução ao Relacionamento entre Tabelas

---------------------------------------------

Em bancos de dados relacionais, as informações são organizadas em diferentes tabelas, cada uma responsável por armazenar determinados tipos de dados.

Essa estrutura permite reduzir redundâncias, organizar as informações e facilitar a manutenção dos dados. Entretanto, para realizar análises completas, frequentemente precisamos combinar informações armazenadas em tabelas diferentes.

Por exemplo, em um sistema comercial, podemos ter:

* Uma tabela de clientes, contendo informações cadastrais.

* Uma tabela de pedidos, contendo as compras realizadas.

* Uma tabela de produtos, contendo os itens comercializados.

* Uma tabela de categorias, classificando os produtos.

Para analisar o faturamento por cliente, por exemplo, precisamos relacionar as informações dos pedidos com os dados cadastrais dos clientes.

O SQL permite realizar essas combinações por meio dos relacionamentos entre tabelas e das operações de `JOIN`.

## 2. Chaves e Identificação de Registros

--------------------------------------

As chaves são elementos fundamentais para estabelecer relacionamentos entre tabelas. Elas permitem identificar registros e conectar informações relacionadas.

### 2.1. Chave Primária (PRIMARY KEY)

A chave primária é uma coluna ou conjunto de colunas que identifica exclusivamente cada registro de uma tabela.

Suas principais características são:

* Deve possuir valores únicos.

* Não pode conter valores NULL.

* Cada tabela pode possuir apenas uma definição de chave primária, embora ela possa ser composta por múltiplas colunas.

Exemplo:

| id_cliente | nome    |
| ---------- | ------- |
| 1          | Ana     |
| 2          | Carlos  |
| 3          | Mariana |

Nesse exemplo, `id_cliente` é a chave primária, pois identifica individualmente cada cliente.

### 2.2. Chave Estrangeira (FOREIGN KEY)

A chave estrangeira é uma coluna ou conjunto de colunas que estabelece uma referência a uma chave de outra tabela.

Ela permite representar relacionamentos entre entidades e, quando definida como restrição no banco de dados, ajuda a garantir a integridade referencial.

Exemplo:

**Tabela Clientes**

| id_cliente | nome   |
| ---------- | ------ |
| 1          | Ana    |
| 2          | Carlos |

**Tabela Pedidos**

| id_pedido | id_cliente | valor |
| --------- | ---------- | ----- |
| 101       | 1          | 250   |
| 102       | 1          | 180   |
| 103       | 2          | 320   |

Na tabela `Pedidos`, a coluna `id_cliente` funciona como chave estrangeira, referenciando a chave primária da tabela `Clientes`.

Assim, conseguimos identificar qual cliente realizou cada pedido.

### 2.3. Chaves Compostas

Uma chave composta é formada por duas ou mais colunas que, em conjunto, identificam exclusivamente um registro.

É utilizada quando nenhuma coluna isoladamente é suficiente para garantir a unicidade.

Exemplo:

| id_pedido | id_produto | quantidade |
| --------- | ---------- | ---------- |
| 101       | 10         | 2          |
| 101       | 15         | 1          |
| 102       | 10         | 3          |

Nesse cenário, a combinação de `id_pedido` e `id_produto` pode identificar cada item de um pedido.

## 3. Tipos de Relacionamento entre Tabelas

----------------------------------------

Os relacionamentos representam como os registros de uma tabela se associam aos registros de outra.

### 3.1. Um para Um (1:1)

Cada registro de uma tabela está relacionado a, no máximo, um registro de outra tabela, e vice-versa.

Exemplo:

* Uma pessoa possui um único cadastro de documento.

* Cada cadastro de documento pertence a uma única pessoa.

Esse relacionamento é menos comum e pode ser utilizado para separar informações complementares ou sensíveis em tabelas diferentes.

### 3.2. Um para Muitos (1:N)

Um registro de uma tabela pode estar relacionado a vários registros de outra tabela, mas cada registro da segunda tabela está associado a apenas um registro da primeira.

Exemplo:

* Um cliente pode realizar vários pedidos.

* Cada pedido pertence a um único cliente.

Esse é um dos relacionamentos mais comuns em bancos de dados relacionais.

### 3.3. Muitos para Muitos (N:N)

Vários registros de uma tabela podem estar relacionados a vários registros de outra.

Exemplo:

* Um pedido pode conter vários produtos.

* Um produto pode estar presente em vários pedidos.

Esse relacionamento normalmente é implementado por meio de uma tabela intermediária, também chamada de tabela associativa.

**Exemplo:**

Tabela `Pedidos`:

| id_pedido |
| --------- |
| 101       |
| 102       |

Tabela `Produtos`:

| id_produto | produto |
| ---------- | ------- |
| 10         | Teclado |
| 15         | Mouse   |

Tabela `Itens_Pedido`:

| id_pedido | id_produto | quantidade |
| --------- | ---------- | ---------- |
| 101       | 10         | 1          |
| 101       | 15         | 2          |
| 102       | 10         | 3          |

A tabela `Itens_Pedido` permite representar a relação entre pedidos e produtos, associando cada pedido aos seus respectivos itens.

## 4. Operações JOIN

-----------------

O `JOIN` é utilizado para combinar registros de duas ou mais tabelas com base em uma condição de relacionamento.

A condição normalmente utiliza colunas que possuem valores correspondentes, como uma chave primária e uma chave estrangeira.

Considere as seguintes tabelas:

**Clientes**

| id_cliente | nome    |
| ---------- | ------- |
| 1          | Ana     |
| 2          | Carlos  |
| 3          | Mariana |

**Pedidos**

| id_pedido | id_cliente | valor |
| --------- | ---------- | ----- |
| 101       | 1          | 250   |
| 102       | 1          | 180   |
| 103       | 2          | 320   |
| 104       | 4          | 150   |

### 4.1. INNER JOIN

O `INNER JOIN` retorna somente os registros que possuem correspondência nas duas tabelas, considerando a condição definida no relacionamento.

**Sintaxe:**


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Pedidos.valor
    
    FROM Clientes
    
    INNER JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente;

**Resultado:**

| nome   | id_pedido | valor |
| ------ | --------- | ----- |
| Ana    | 101       | 250   |
| Ana    | 102       | 180   |
| Carlos | 103       | 320   |

O pedido 104 não aparece porque não existe um cliente correspondente na tabela `Clientes`. Mariana também não aparece porque não possui pedidos.

**Quando utilizar:**

* Identificar clientes que realizaram pedidos.

* Analisar produtos efetivamente vendidos.

* Relacionar registros que possuem correspondência entre tabelas.

### 4.2. LEFT JOIN (LEFT OUTER JOIN)

O `LEFT JOIN` retorna todos os registros da tabela à esquerda da operação, mesmo quando não existe correspondência na tabela à direita.

Quando não existe correspondência, as colunas da tabela à direita recebem valores NULL.

**Sintaxe:**


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Pedidos.valor
    
    FROM Clientes
    
    LEFT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente;

**Resultado:**

| nome    | id_pedido | valor |
| ------- | --------- | ----- |
| Ana     | 101       | 250   |
| Ana     | 102       | 180   |
| Carlos  | 103       | 320   |
| Mariana | NULL      | NULL  |

Mariana aparece no resultado porque o `LEFT JOIN` preserva todos os registros da tabela `Clientes`.

**Quando utilizar:**

* Identificar clientes que nunca realizaram pedidos.

* Listar todos os produtos, inclusive aqueles sem vendas.

* Comparar cadastros existentes com registros de movimentação.

Uma aplicação comum é identificar registros sem correspondência:


    SELECT
        Clientes.id_cliente,
        Clientes.nome
    
    FROM Clientes
    
    LEFT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente
    
    WHERE Pedidos.id_pedido IS NULL;

Nesse caso, o resultado apresenta apenas os clientes que não possuem pedidos.

### 4.3. RIGHT JOIN (RIGHT OUTER JOIN)

O `RIGHT JOIN` funciona de maneira semelhante ao `LEFT JOIN`, mas preserva todos os registros da tabela à direita da operação.

Quando não existe correspondência na tabela à esquerda, suas colunas recebem valores NULL.

**Sintaxe:**


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Pedidos.valor
    
    FROM Clientes
    
    RIGHT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente;

**Resultado:**

| nome   | id_pedido | valor |
| ------ | --------- | ----- |
| Ana    | 101       | 250   |
| Ana    | 102       | 180   |
| Carlos | 103       | 320   |
| NULL   | 104       | 150   |

O pedido 104 aparece porque o `RIGHT JOIN` preserva todos os registros da tabela `Pedidos`.

**Quando utilizar:**

* Preservar todos os registros de uma tabela posicionada à direita.

* Identificar registros que não possuem correspondência na tabela de referência.

Na prática, muitos cenários que utilizam `RIGHT JOIN` podem ser escritos com `LEFT JOIN`, simplesmente invertendo a ordem das tabelas.

### 4.4. FULL OUTER JOIN

O `FULL OUTER JOIN` retorna todos os registros das duas tabelas, combinando aqueles que possuem correspondência e preservando também os registros sem correspondência.

Quando não existe correspondência, as colunas da tabela sem registro correspondente recebem NULL.

**Sintaxe:**


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Pedidos.valor
    
    FROM Clientes
    
    FULL OUTER JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente;

**Resultado:**

| nome    | id_pedido | valor |
| ------- | --------- | ----- |
| Ana     | 101       | 250   |
| Ana     | 102       | 180   |
| Carlos  | 103       | 320   |
| Mariana | NULL      | NULL  |
| NULL    | 104       | 150   |

**Quando utilizar:**

* Comparar duas bases e identificar registros correspondentes e não correspondentes.

* Conciliar informações de diferentes sistemas.

* Identificar diferenças entre cadastros e movimentações.

**Observação:** nem todos os bancos de dados oferecem suporte direto ao `FULL OUTER JOIN`. A disponibilidade e a sintaxe devem ser verificadas no SGBD utilizado.

### 4.5. CROSS JOIN

O `CROSS JOIN` retorna o produto cartesiano entre duas tabelas, combinando cada registro da primeira tabela com todos os registros da segunda.

**Sintaxe:**


    SELECT
        Clientes.nome,
        Produtos.produto
    
    FROM Clientes
    
    CROSS JOIN Produtos;

Se a primeira tabela possuir 3 registros e a segunda possuir 4, o resultado terá 12 combinações.

**Quando utilizar:**

* Criar combinações entre conjuntos de dados.

* Gerar cenários de simulação.

* Construir matrizes de possibilidades.

É importante ter cuidado, pois o volume de registros pode crescer rapidamente.

## 5. Relacionando Mais de Duas Tabelas

------------------------------------

Uma consulta pode combinar várias tabelas por meio de múltiplas operações `JOIN`.

Isso permite construir análises que dependem de informações distribuídas em diferentes entidades.

Exemplo: identificar os clientes, seus pedidos e os produtos adquiridos.


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Produtos.produto,
        Itens_Pedido.quantidade
    
    FROM Clientes
    
    INNER JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente
    
    INNER JOIN Itens_Pedido
        ON Pedidos.id_pedido = Itens_Pedido.id_pedido
    
    INNER JOIN Produtos
        ON Itens_Pedido.id_produto = Produtos.id_produto;

Nesse exemplo, a consulta percorre a cadeia de relacionamentos:

1. Clientes com Pedidos.

2. Pedidos com Itens_Pedido.

3. Itens_Pedido com Produtos.

Cada operação `JOIN` adiciona informações de uma nova tabela ao resultado.

A ordem dos relacionamentos deve respeitar as chaves e a estrutura lógica dos dados.

## 6. Condições de Relacionamento: ON e WHERE

------------------------------------------

As cláusulas `ON` e `WHERE` possuem finalidades diferentes em uma consulta com `JOIN`.

* `ON`: define a condição utilizada para relacionar os registros das tabelas.

* `WHERE`: filtra os registros do resultado da consulta.

Exemplo:


    SELECT
        Clientes.nome,
        Pedidos.valor
    
    FROM Clientes
    
    LEFT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente
    
    WHERE Clientes.id_cliente = 1;

Nesse caso:

* O `ON` estabelece a relação entre clientes e pedidos.

* O `WHERE` limita o resultado ao cliente de identificador 1.

### 6.1. Atenção ao uso do WHERE com LEFT JOIN

Uma condição aplicada no `WHERE` pode alterar o comportamento esperado de um `LEFT JOIN`.

Exemplo:


    SELECT
        Clientes.nome,
        Pedidos.id_pedido
    
    FROM Clientes
    
    LEFT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente
    
    WHERE Pedidos.id_pedido IS NOT NULL;

Essa condição elimina os registros sem correspondência, fazendo com que o resultado apresente apenas clientes que possuem pedidos.

Em determinadas situações, isso equivale ao resultado de um `INNER JOIN`.

Se a intenção for preservar todos os clientes, mas relacionar somente pedidos acima de determinado valor, a condição pode ser colocada no `ON`:


    SELECT
        Clientes.nome,
        Pedidos.id_pedido,
        Pedidos.valor
    
    FROM Clientes
    
    LEFT JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente
        AND Pedidos.valor > 200;

Assim, todos os clientes continuam aparecendo, mas somente pedidos acima de 200 são relacionados.

## 7. Cardinalidade e Duplicação de Registros

------------------------------------------

Um dos pontos mais importantes ao trabalhar com relacionamentos é compreender como a cardinalidade afeta o resultado das consultas.

Quando uma tabela possui múltiplos registros relacionados a um único registro de outra tabela, o resultado do `JOIN` pode apresentar linhas repetidas em relação à entidade original.

Exemplo:

**Clientes**

| id_cliente | nome   |
| ---------- | ------ |
| 1          | Ana    |
| 2          | Carlos |

**Pedidos**

| id_pedido | id_cliente | valor |
| --------- | ---------- | ----- |
| 101       | 1          | 250   |
| 102       | 1          | 180   |
| 103       | 1          | 320   |
| 104       | 2          | 150   |

Ao relacionar as tabelas, Ana aparecerá três vezes, pois possui três pedidos.

Isso não significa necessariamente que o resultado esteja incorreto. Cada linha representa uma combinação válida entre um cliente e um pedido.

Entretanto, é necessário considerar a granularidade da análise.

### 7.1. O que é granularidade?

Granularidade representa o nível de detalhe de uma tabela ou resultado.

Exemplos:

* Uma linha por cliente.

* Uma linha por pedido.

* Uma linha por produto.

* Uma linha por item de pedido.

Antes de realizar um `JOIN`, é importante entender a granularidade das tabelas envolvidas e qual será a granularidade esperada no resultado.

### 7.2. Como os JOINs podem distorcer indicadores

Considere uma tabela de clientes e outra de pedidos.

Se um cliente possui cinco pedidos, seu registro será repetido cinco vezes após o relacionamento.

Ao calcular a quantidade de clientes com `COUNT(*)`, o resultado poderá contar combinações entre clientes e pedidos, e não clientes únicos.

Para contar clientes distintos:


    SELECT
        COUNT(DISTINCT Clientes.id_cliente) AS total_clientes
    
    FROM Clientes
    
    INNER JOIN Pedidos
        ON Clientes.id_cliente = Pedidos.id_cliente;

O uso de `DISTINCT` deve ser intencional. Ele não deve ser utilizado apenas para esconder duplicações inesperadas, pois elas podem indicar problemas na lógica do relacionamento.

### 7.3. Relacionamentos Muitos para Muitos e multiplicação de linhas

Relacionamentos muitos para muitos exigem atenção especial.

Quando duas tabelas possuem múltiplos registros correspondentes entre si, a combinação pode gerar diversas linhas.

Por exemplo, se um registro de uma tabela estiver relacionado a três registros de outra, e esses registros também encontrarem múltiplas correspondências em uma terceira tabela, o resultado poderá crescer significativamente.

Por isso, é fundamental conhecer as chaves, a cardinalidade e a granularidade antes de combinar tabelas.

## 8. Boas Práticas ao Utilizar JOINs

----------------------------------

* **Identifique as chaves:** entenda quais colunas estabelecem o relacionamento entre as tabelas.

* **Conheça a cardinalidade:** verifique se a relação é 1:1, 1:N ou N:N.

* **Defina a granularidade esperada:** saiba o que cada linha do resultado representa.

* **Utilize aliases:** simplifique a leitura de consultas com várias tabelas.

* **Evite SELECT * em consultas complexas:** selecione apenas as colunas necessárias.

* **Verifique duplicações:** compare a quantidade de registros antes e depois dos relacionamentos.

* **Atenção aos valores NULL:** registros sem correspondência podem afetar filtros e agregações.

* **Valide os resultados:** compare indicadores obtidos antes e depois de adicionar novos relacionamentos.

### 8.1. Utilizando aliases

Aliases permitem atribuir nomes temporários às tabelas durante a execução da consulta.

Exemplo:


    SELECT
        c.nome,
        p.id_pedido,
        p.valor
    
    FROM Clientes AS c
    
    INNER JOIN Pedidos AS p
        ON c.id_cliente = p.id_cliente;

Nesse exemplo:

* `c` representa a tabela `Clientes`.

* `p` representa a tabela `Pedidos`.

O uso de aliases facilita a leitura e reduz a necessidade de escrever os nomes completos das tabelas.

## 9. Aplicações em Business Intelligence e Análise de Dados

---------------------------------------------------------

Os relacionamentos entre tabelas são essenciais para construir análises que integram informações de diferentes áreas de negócio.

Algumas aplicações comuns:

| Análise                             | Relacionamentos necessários            |
| ----------------------------------- | -------------------------------------- |
| Faturamento por cliente             | Clientes e Pedidos                     |
| Produtos mais vendidos              | Produtos, Itens de Pedido e Pedidos    |
| Clientes sem compras                | Clientes e Pedidos                     |
| Vendas por categoria                | Produtos, Categorias e Itens de Pedido |
| Ticket médio por cliente            | Clientes e Pedidos                     |
| Pedidos sem cadastro correspondente | Pedidos e Clientes                     |

A capacidade de relacionar corretamente as tabelas permite construir indicadores mais completos e confiáveis.

Em projetos de BI, essa etapa também é fundamental para preparar bases que serão utilizadas em relatórios, dashboards e análises gerenciais.

## 10. Resumo dos Principais JOINs

-------------------------------

| Tipo            | Comportamento                                                        |
| --------------- | -------------------------------------------------------------------- |
| INNER JOIN      | Retorna apenas registros correspondentes nas duas tabelas.           |
| LEFT JOIN       | Preserva todos os registros da tabela à esquerda.                    |
| RIGHT JOIN      | Preserva todos os registros da tabela à direita.                     |
| FULL OUTER JOIN | Preserva todos os registros das duas tabelas.                        |
| CROSS JOIN      | Combina cada registro de uma tabela com todos os registros da outra. |

## 11. Conclusão

-------------

Relacionar tabelas é uma das operações mais importantes em SQL, pois permite integrar informações distribuídas em diferentes estruturas de um banco de dados.

Para utilizar `JOINs` corretamente, não basta conhecer sua sintaxe. É necessário compreender as chaves, a cardinalidade, a granularidade e os possíveis efeitos da combinação de registros.

Esses conceitos são fundamentais para evitar duplicações indevidas, preservar a integridade das análises e construir consultas confiáveis para aplicações de Business Intelligence e análise de dados.
