02 - Fundamentos de SQL e Consultas
===================================

## 1. Visão Geral

--------------

SQL (_Structured Query Language_) é uma linguagem utilizada para consultar, manipular e administrar dados armazenados em bancos de dados relacionais.

No contexto de análise de dados, SQL é uma das principais ferramentas para extrair informações, filtrar registros, combinar condições e preparar conjuntos de dados que posteriormente serão utilizados em relatórios, indicadores e dashboards.

Diferentemente de ferramentas como Excel, nas quais frequentemente trabalhamos diretamente com células e intervalos, SQL permite consultar grandes volumes de dados por meio de instruções estruturadas, especificando quais informações devem ser recuperadas e quais condições precisam ser atendidas.

Nesta seção são abordados os fundamentos da linguagem, com foco na construção de consultas e extração de dados:

* Estrutura básica de consultas SQL.

* Comandos `SELECT` e `FROM`.

* Filtragem de registros com `WHERE`.

* Operadores de comparação e operadores lógicos.

* Ordenação de resultados com `ORDER BY`.

* Limitação de registros com `LIMIT`.

* Criação de colunas calculadas.

* Utilização de aliases.

* Construção de consultas com múltiplas condições.

* * *

## 2. Fundamentos de Bancos de Dados Relacionais

---------------------------------------------

Antes de desenvolver consultas SQL, é importante compreender como os dados são organizados em bancos de dados relacionais.

### 2.1. Banco de Dados

Um banco de dados é uma estrutura organizada para armazenar, gerenciar e disponibilizar informações.

Em bancos de dados relacionais, as informações são organizadas principalmente em tabelas, que podem possuir relacionamentos entre si.

Exemplo de um banco de dados de uma empresa comercial:
    Banco de Dados: Empresa├── Clientes├── Produtos├── Pedidos├── Itens_Pedido└── Pagamentos

Cada tabela representa uma entidade ou conjunto de informações relacionadas a determinado contexto do negócio.

### 2.2. Tabelas, Linhas e Colunas

Uma tabela é composta por linhas e colunas.

* **Tabela:** representa um conjunto estruturado de informações.

* **Coluna:** representa um atributo ou característica dos registros.

* **Linha (registro):** representa uma ocorrência individual armazenada na tabela.

* **Campo:** valor armazenado em uma determinada posição, correspondente à interseção entre uma linha e uma coluna.

Exemplo de uma tabela de produtos:

| SKU | Produto | Categoria   | Preço  |
| --- | ------- | ----------- | ------ |
| 101 | Mouse   | Periféricos | 80,00  |
| 102 | Teclado | Periféricos | 150,00 |
| 103 | Monitor | Hardware    | 900,00 |
| 104 | Headset | Acessórios  | 200,00 |

Nesse exemplo:

* A tabela representa o cadastro de produtos.

* `SKU`, `Produto`, `Categoria` e `Preço` são colunas.

* Cada produto representa um registro.

* O SKU funciona como identificador individual de cada produto.

### 2.3. Tipos de Dados

As colunas de uma tabela possuem tipos de dados que determinam quais valores podem ser armazenados e quais operações podem ser realizadas sobre eles.

Os principais tipos são:

| Tipo                  | Descrição                                                            | Exemplos              |
| --------------------- | -------------------------------------------------------------------- | --------------------- |
| `INTEGER`             | Números inteiros                                                     | 10, 250, -5           |
| `DECIMAL` / `NUMERIC` | Números decimais com precisão definida                               | 150.75, 99.99         |
| `FLOAT` / `REAL`      | Números de ponto flutuante                                           | 10.5, 3.14159         |
| `VARCHAR`             | Texto com tamanho variável                                           | 'Produto A'           |
| `CHAR`                | Texto com tamanho fixo                                               | 'SP'                  |
| `TEXT`                | Texto de tamanho variável, geralmente sem limite pequeno predefinido | Descrições extensas   |
| `DATE`                | Datas                                                                | '2026-12-22'          |
| `TIME`                | Horários                                                             | '14:30:00'            |
| `TIMESTAMP`           | Data e horário                                                       | '2026-12-22 14:30:00' |
| `BOOLEAN`             | Valores lógicos                                                      | TRUE, FALSE           |

A escolha correta dos tipos de dados é importante para garantir a integridade das informações e permitir que as operações sejam executadas adequadamente.

Por exemplo, um preço deve ser armazenado em um tipo numérico, permitindo cálculos matemáticos, enquanto o nome de um produto deve ser armazenado em um tipo textual.

**Observação:** os tipos disponíveis e seus comportamentos podem variar entre os sistemas gerenciadores de bancos de dados (SGBDs).

* * *

## 3. Estrutura Básica de uma Consulta SQL

---------------------------------------

Uma consulta SQL é construída por meio de cláusulas que determinam quais dados serão recuperados, de onde serão obtidos e quais condições deverão ser atendidas.

A estrutura básica é:


    SELECT
        coluna1,
        coluna2
    
    FROM tabela
    
    WHERE condição
    
    ORDER BY coluna1 ASC
    
    LIMIT 10;

Cada cláusula possui uma finalidade específica:

| Cláusula   | Finalidade                                            |
| ---------- | ----------------------------------------------------- |
| `SELECT`   | Define quais colunas serão retornadas.                |
| `FROM`     | Define a tabela ou fonte de dados utilizada.          |
| `WHERE`    | Filtra os registros conforme condições estabelecidas. |
| `ORDER BY` | Ordena os resultados.                                 |
| `LIMIT`    | Limita a quantidade de registros retornados.          |

Nem todas as cláusulas são obrigatórias. Uma consulta simples pode utilizar apenas `SELECT` e `FROM`.

### 3.1. SELECT - Selecionando Colunas

A instrução `SELECT` determina quais informações devem ser retornadas pela consulta.

Sintaxe:


    SELECT
        coluna1,
        coluna2
    
    FROM tabela;

Exemplo:


    SELECT
        Produto,
        Preço
    
    FROM Produtos;

Resultado:

| Produto | Preço  |
| ------- | ------ |
| Mouse   | 80,00  |
| Teclado | 150,00 |
| Monitor | 900,00 |
| Headset | 200,00 |

A consulta retorna somente as colunas `Produto` e `Preço`, independentemente de quantas outras colunas existam na tabela original.

#### Selecionando todas as colunas

Para retornar todas as colunas de uma tabela, utiliza-se o caractere `*`.


    SELECT *
    
    FROM Produtos;

Essa instrução retorna todas as colunas disponíveis na tabela.

Embora seja bastante útil durante explorações iniciais, não é recomendável utilizar `SELECT *` indiscriminadamente em consultas destinadas à produção.

Isso acontece porque:

* Retorna informações que podem não ser necessárias.

* Pode aumentar o volume de dados transferidos.

* Dificulta a identificação das colunas utilizadas.

* Pode tornar consultas mais sensíveis a alterações na estrutura da tabela.

**Boa prática:** selecione explicitamente as colunas necessárias sempre que possível.

#### Selecionando valores constantes

Também é possível retornar valores constantes diretamente em uma consulta, sem necessariamente consultar uma tabela.


    SELECT
        'Análise Comercial' AS Departamento,
        2026 AS Ano;

Esse recurso pode ser útil para criar identificadores, parâmetros ou informações complementares em conjuntos de resultados.

* * *

### 3.2. FROM - Definindo a Fonte dos Dados

A cláusula `FROM` determina de onde as informações serão recuperadas.


    SELECT
        Produto,
        Preço
    
    FROM Produtos;

Nesse exemplo, `Produtos` é a tabela utilizada como fonte dos dados.

Em consultas mais complexas, a cláusula `FROM` também pode receber outras estruturas, como:

* Múltiplas tabelas.

* Subconsultas.

* CTEs.

* Views.

Essas possibilidades permitem construir consultas mais elaboradas, combinando diferentes fontes de informação.

#### Utilizando nomes de tabelas e schemas

Em bancos de dados que organizam tabelas em schemas, pode ser necessário especificar o schema antes do nome da tabela.


    SELECT *
    
    FROM comercial.Produtos;

Nesse exemplo:

* `comercial` é o schema.

* `Produtos` é a tabela.

O schema funciona como uma estrutura de organização dentro do banco de dados, permitindo separar objetos por departamentos, sistemas ou finalidades.

* * *

## 4. Aliases - Renomeando Colunas e Tabelas

-----------------------------------------

Aliases são nomes alternativos atribuídos temporariamente a colunas ou tabelas durante a execução de uma consulta.

São utilizados principalmente para melhorar a legibilidade, simplificar referências e apresentar resultados com nomes mais compreensíveis.

### 4.1. Alias de Colunas

Utiliza-se a palavra-chave `AS` para atribuir um nome alternativo a uma coluna.


    SELECT
        Produto AS Nome_Produto,
        Preço AS Valor_Unitario
    
    FROM Produtos;

Resultado:

| Nome_Produto | Valor_Unitario |
| ------------ | -------------- |
| Mouse        | 80,00          |
| Teclado      | 150,00         |
| Monitor      | 900,00         |
| Headset      | 200,00         |

O alias modifica apenas o nome apresentado no resultado da consulta. Ele não altera o nome original da coluna armazenada no banco de dados.

A palavra-chave `AS` pode ser omitida em muitos SGBDs:


    SELECT
        Produto Nome_Produto,
        Preço Valor_Unitario
    
    FROM Produtos;

Entretanto, utilizá-la explicitamente tende a melhorar a clareza do código.

### 4.2. Alias de Tabelas

Também é possível atribuir nomes alternativos às tabelas.


    SELECT
        p.Produto,
        p.Preço
    
    FROM Produtos AS p;

Nesse exemplo, `p` é o alias da tabela `Produtos`.

Em vez de escrever o nome completo da tabela sempre que uma coluna for referenciada, utiliza-se seu alias.

Esse recurso é especialmente importante quando trabalhamos com múltiplas tabelas, principalmente em operações de `JOIN`.

Exemplo:


    SELECT
        p.Produto,
        p.Preço
    
    FROM Produtos AS p
    
    WHERE p.Preço > 100;

**Boa prática:** utilize aliases curtos, mas que mantenham uma relação clara com o nome da tabela.

* * *

## 5. WHERE - Filtragem de Registros

---------------------------------

A cláusula `WHERE` permite selecionar somente os registros que atendem a determinadas condições.

É uma das instruções mais importantes para análise de dados, pois permite restringir o conjunto de informações antes de realizar outras operações.

Sintaxe:


    SELECT colunas
    
    FROM tabela
    
    WHERE condição;

Exemplo:


    SELECT *
    
    FROM Produtos
    
    WHERE Preço > 100;

Resultado:

| SKU | Produto | Categoria   | Preço  |
| --- | ------- | ----------- | ------ |
| 102 | Teclado | Periféricos | 150,00 |
| 103 | Monitor | Hardware    | 900,00 |
| 104 | Headset | Acessórios  | 200,00 |

Somente os produtos cujo preço seja superior a 100 serão retornados.

### 5.1. Operadores de Comparação

Os operadores de comparação permitem avaliar a relação entre dois valores.

| Operador | Significado                                 |
| -------- | ------------------------------------------- |
| `=`      | Igual a                                     |
| `<>`     | Diferente de                                |
| `!=`     | Diferente de (suportado por diversos SGBDs) |
| `>`      | Maior que                                   |
| `<`      | Menor que                                   |
| `>=`     | Maior ou igual a                            |
| `<=`     | Menor ou igual a                            |

Exemplos:

**Igualdade:**


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria = 'Periféricos';

**Diferença:**


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria <> 'Periféricos';

**Maior que:**


    SELECT *
    
    FROM Produtos
    
    WHERE Preço > 200;

**Menor ou igual a:**


    SELECT *
    
    FROM Produtos
    
    WHERE Preço <= 150;

É importante observar que valores textuais e datas normalmente precisam ser delimitados por aspas simples, enquanto valores numéricos são informados diretamente.

* * *

### 5.2. Operadores Lógicos

Os operadores lógicos permitem combinar diferentes condições dentro de uma consulta.

Os principais são:

* `AND`

* `OR`

* `NOT`

#### AND - E

O operador `AND` exige que todas as condições sejam verdadeiras para que um registro seja retornado.


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria = 'Periféricos'
        AND Preço > 100;

Nesse exemplo, serão retornados somente produtos que:

1. Pertencem à categoria Periféricos.

2. Possuem preço superior a 100.

As duas condições precisam ser atendidas simultaneamente.

#### OR - OU

O operador `OR` permite que um registro seja retornado quando pelo menos uma das condições for verdadeira.


    SELECT *
    
    FROM ProdutosW
    
    WHERE Categoria = 'Periféricos'
        OR Categoria = 'Hardware';

Nesse caso, serão retornados produtos pertencentes a qualquer uma das duas categorias.

#### NOT - NÃO

O operador `NOT` inverte o resultado lógico de uma condição.


    SELECT *
    
    FROM Produtos
    
    WHERE NOT Categoria = 'Periféricos';

Essa consulta retorna produtos que não pertencem à categoria Periféricos.

Também é possível utilizar `NOT` em conjunto com outros operadores, como `NOT IN`, `NOT BETWEEN` e `NOT LIKE`.

### 5.3. Precedência dos Operadores Lógicos

Quando uma consulta contém diferentes operadores lógicos, a ordem de avaliação precisa ser considerada.

De maneira geral:

1. `NOT`

2. `AND`

3. `OR`

Exemplo:


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria = 'Periféricos'
        OR Categoria = 'Hardware'
        AND Preço > 500;

A condição é interpretada como:
    Categoria = 'Periféricos'OR(Categoria = 'Hardware' AND Preço > 500)

Isso significa que todos os produtos da categoria Periféricos serão retornados, independentemente do preço, enquanto produtos de Hardware precisarão possuir preço superior a 500.

Para evitar ambiguidades, utilize parênteses:


    SELECT *
    
    FROM Produtos
    
    WHERE
        (Categoria = 'Periféricos'
            OR Categoria = 'Hardware')
        AND Preço > 100;

Agora, o filtro de preço será aplicado às duas categorias.

**Boa prática:** utilize parênteses sempre que combinar diferentes operadores lógicos, principalmente em condições mais complexas.

* * *

### 5.4. IN - Comparação com Múltiplos Valores

O operador `IN` permite verificar se determinado campo corresponde a algum dos valores de uma lista.

É uma alternativa mais organizada do que escrever várias condições utilizando `OR`.

Sem `IN`:


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria = 'Periféricos'
        OR Categoria = 'Hardware'
        OR Categoria = 'Acessórios';

Com `IN`:


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria IN ('Periféricos', 'Hardware', 'Acessórios');

As duas consultas possuem a mesma finalidade.

Também existe o operador `NOT IN`, utilizado para excluir registros que correspondam aos valores informados.


    SELECT *
    
    FROM Produtos
    
    WHERE Categoria NOT IN ('Periféricos', 'Hardware');

**Observação:** tenha cuidado ao utilizar `NOT IN` com listas ou subconsultas que contenham `NULL`, pois isso pode produzir resultados inesperados devido à lógica de três valores do SQL.

* * *

### 5.5. BETWEEN - Filtragem por Intervalo

O operador `BETWEEN` permite selecionar valores que estejam dentro de determinado intervalo.


    SELECT *
    
    FROM Produtos
    
    WHERE Preço BETWEEN 100 AND 500;

O operador considera os dois limites do intervalo, ou seja, equivale a:


    SELECT *
    
    FROM Produtos
    
    WHERE Preço >= 100
        AND Preço <= 500;

Também é possível utilizar `NOT BETWEEN` para selecionar valores fora do intervalo.


    SELECT *
    
    FROM Produtos
    
    WHERE Preço NOT BETWEEN 100 AND 500;

O `BETWEEN` também pode ser utilizado com datas.


    SELECT *
    
    FROM Pedidos
    
    WHERE Data_Pedido BETWEEN '2026-01-01' AND '2026-12-31';

**Atenção:** ao utilizar `BETWEEN` com colunas que armazenam data e horário (`TIMESTAMP`), o limite final pode representar meia-noite do dia informado. Para incluir todo o último dia, uma abordagem mais segura é utilizar um intervalo semiaberto:


    SELECT *
    
    FROM Pedidos
    
    WHERE Data_Pedido >= '2026-01-01'AND Data_Pedido < '2027-01-01';

* * *

### 5.6. LIKE - Pesquisa por Padrões Textuais

O operador `LIKE` permite filtrar registros com base em padrões encontrados em campos textuais.

É utilizado principalmente quando não conhecemos o conteúdo completo de um campo ou quando desejamos localizar registros que contenham determinada sequência de caracteres.

Os principais caracteres curingas são:

| Caractere | Função                              |
| --------- | ----------------------------------- |
| `%`       | Representa zero ou mais caracteres. |
| `_`       | Representa exatamente um caractere. |

Exemplos:

**Começa com determinada sequência:**


    SELECT *
    
    FROM Produtos
    
    WHERE Produto LIKE 'Mouse%';

Retorna produtos cujo nome começa com Mouse.

**Termina com determinada sequência:**


    SELECT *
    
    FROM Produtos
    
    WHERE Produto LIKE '%Gamer';

Retorna produtos cujo nome termina com Gamer.

**Contém determinada sequência:**


    SELECT *
    
    FROM Produtos
    
    WHERE Produto LIKE '%Wireless%';

Retorna produtos que possuem Wireless em qualquer posição do nome.

**Substituição de um único caractere:**


    SELECT *
    
    FROM Produtos
    
    WHERE SKU LIKE '10_';

O padrão corresponde a valores textuais de três caracteres que começam com `10`.

#### LIKE e ILIKE

Em alguns bancos de dados, como PostgreSQL, existe o operador `ILIKE`, que realiza comparações textuais sem diferenciar letras maiúsculas e minúsculas.


    SELECT *
    
    FROM Produtos
    
    WHERE Produto ILIKE '%mouse%';

O operador `LIKE` possui comportamento dependente do SGBD e da configuração de collation utilizada. Portanto, não se deve presumir que todas as implementações sejam sensíveis ou insensíveis a maiúsculas e minúsculas.

* * *

### 5.7. NULL - Valores Ausentes

`NULL` representa a ausência de um valor conhecido ou disponível em determinado campo.

É importante compreender que `NULL` não significa necessariamente:

* Zero.

* Texto vazio.

* Valor falso.

* Um campo contendo a palavra "NULL".

Ele representa uma informação desconhecida, inexistente ou não informada.

Para identificar registros com valores nulos, utiliza-se `IS NULL`.


    SELECT *
    
    FROM Produtos
    
    WHERE Descrição IS NULL;

Para identificar registros preenchidos:


    SELECT *
    
    FROM Produtos
    
    WHERE Descrição IS NOT NULL;

Não se deve utilizar:


    WHERE Descrição = NULL;

Isso acontece porque `NULL` não pode ser comparado utilizando os operadores tradicionais de igualdade.

#### Lógica de três valores

O SQL trabalha com três possíveis resultados lógicos:

* `TRUE`: verdadeiro.

* `FALSE`: falso.

* `UNKNOWN`: desconhecido.

Uma comparação envolvendo `NULL` geralmente resulta em `UNKNOWN`.

Por exemplo:


    SELECT *
    
    FROM Produtos
    
    WHERE Preço > NULL;

Essa condição não retornará registros, pois a comparação não pode ser determinada.

Essa característica também influencia o comportamento dos operadores `AND`, `OR` e `NOT`.

**Importância para análise de dados:** identificar valores ausentes é fundamental para evitar interpretações incorretas, principalmente em indicadores, filtros e cálculos.

* * *

## 6. ORDER BY - Ordenação de Resultados

-------------------------------------

A cláusula `ORDER BY` permite organizar os registros retornados por uma consulta de acordo com uma ou mais colunas.

Sintaxe:


    SELECT colunas
    
    FROM tabela
    
    ORDER BY coluna;

Existem duas formas principais de ordenação:

* `ASC`: ordem crescente.

* `DESC`: ordem decrescente.

Quando nenhuma direção é especificada, o padrão geralmente é `ASC`.

### 6.1. Ordenação Crescente

    SELECT *
    
    FROM Produtos
    
    ORDER BY Preço ASC;

Resultado organizado do menor para o maior preço.

### 6.2. Ordenação Decrescente

    SELECT *
    
    FROM Produtos
    
    ORDER BY Preço DESC;

Resultado organizado do maior para o menor preço.

Esse tipo de ordenação é bastante utilizado para identificar:

* Produtos mais caros.

* Produtos mais baratos.

* Maiores faturamentos.

* Clientes com maior volume de compras.

* Pedidos mais recentes.

### 6.3. Ordenação por Múltiplas Colunas

É possível utilizar mais de uma coluna na cláusula `ORDER BY`.


    SELECT *
    
    FROM Produtos
    
    ORDER BY Categoria ASC, Preço DESC;

Nesse exemplo:

1. Os produtos são organizados alfabeticamente por categoria.

2. Dentro de cada categoria, são organizados do maior para o menor preço.

A segunda coluna é utilizada como critério de desempate da primeira.

### 6.4. Ordenação por Posição da Coluna

Alguns SGBDs permitem ordenar os resultados utilizando a posição das colunas apresentadas no `SELECT`.


    SELECT
        Produto,
        Categoria,
        Preço
    
    FROM Produtos
    
    ORDER BY 3 DESC;

Nesse exemplo, `3` representa a terceira coluna selecionada, ou seja, `Preço`.

Embora seja permitido em diversos bancos de dados, esse recurso não é a melhor prática para consultas que precisam ser mantidas por outras pessoas.

Isso ocorre porque a alteração da ordem das colunas no `SELECT` pode modificar o comportamento da ordenação.

**Boa prática:** prefira informar o nome da coluna.

* * *

## 7. LIMIT - Limitando a Quantidade de Registros

----------------------------------------------

A cláusula `LIMIT` permite restringir a quantidade de registros retornados por uma consulta.

É especialmente útil durante análises exploratórias, quando não é necessário recuperar todos os registros de uma tabela.

Sintaxe:



```
SELECT *

FROM Produtos
LIMIT 10;
```

A consulta retorna, no máximo, dez registros.

### 7.1. LIMIT em Análises

Uma aplicação bastante comum é identificar os registros com maiores ou menores valores.

Exemplo: identificar os dez produtos mais caros.


    SELECT
        Produto,
        Preço
    
    FROM Produtos
    
    ORDER BY Preço DESC
    
    LIMIT 10;

A consulta primeiro organiza os produtos pelo preço em ordem decrescente e depois retorna somente os dez primeiros.

Também é possível identificar os produtos mais baratos:


    SELECT
        Produto,
        Preço
    
    FROM Produtos
    
    ORDER BY Preço ASC
    
    LIMIT 10;

**Importante:** utilizar `LIMIT` sem `ORDER BY` não garante quais registros serão retornados. A ordem dos resultados pode variar entre execuções.

### 7.2. LIMIT e OFFSET

O `OFFSET` permite ignorar determinada quantidade de registros antes de retornar os resultados.


    SELECT *
    
    FROM Produtos
    
    ORDER BY SKU
    
    LIMIT 10
    
    OFFSET 20;

Nesse exemplo:

* Os primeiros 20 registros são ignorados.

* Os 10 registros seguintes são retornados.

Esse recurso é utilizado principalmente para implementar paginação de resultados.

A paginação é útil quando trabalhamos com grandes volumes de dados e desejamos apresentar os resultados em blocos menores.

**Observação:** `LIMIT` e `OFFSET` são amplamente utilizados em PostgreSQL e outros SGBDs, mas não constituem a sintaxe universal de todos os bancos de dados. SQL Server, por exemplo, possui alternativas como `TOP` e `OFFSET ... FETCH`.

* * *

## 8. Colunas Calculadas e Expressões SQL

--------------------------------------

Uma consulta SQL não precisa apenas recuperar informações já existentes na tabela. Também é possível realizar operações matemáticas e criar colunas calculadas diretamente no resultado.

Esse recurso permite enriquecer as informações sem modificar a estrutura original do banco de dados.

### 8.1. Operações Aritméticas

Os principais operadores matemáticos disponíveis são:

| Operador | Operação                             | Exemplo  |
| -------- | ------------------------------------ | -------- |
| `+`      | Adição                               | `10 + 5` |
| `-`      | Subtração                            | `10 - 5` |
| `*`      | Multiplicação                        | `10 * 5` |
| `/`      | Divisão                              | `10 / 5` |
| `%`      | Resto da divisão (em diversos SGBDs) | `10 % 3` |

Exemplo:


    SELECT
        Produto,
        Preço,
        Preço * 1.10 AS Preço_Com_Reajuste
    
    FROM Produtos;

Nesse caso, uma nova coluna é criada no resultado, representando o preço com reajuste de 10%.

O valor original da coluna `Preço` não é alterado.

### 8.2. Cálculos entre Colunas

Também é possível realizar operações utilizando diferentes colunas de uma mesma tabela.

Considere uma tabela de itens de pedidos:

| Produto | Quantidade | Preço_Unitario |
| ------- | ---------- | -------------- |
| Mouse   | 10         | 80,00          |
| Teclado | 5          | 150,00         |
| Monitor | 2          | 900,00         |

Para calcular o valor total de cada item:


    SELECT
        Produto,
        Quantidade,
        Preço_Unitario,
        Quantidade * Preço_Unitario AS Valor_Total
    
    FROM Itens_Pedido;

Resultado:

| Produto | Quantidade | Preço_Unitario | Valor_Total |
| ------- | ---------- | -------------- | ----------- |
| Mouse   | 10         | 80,00          | 800,00      |
| Teclado | 5          | 150,00         | 750,00      |
| Monitor | 2          | 900,00         | 1.800,00    |

Esse tipo de operação é bastante utilizado para calcular:

* Valor total de pedidos.

* Receita por produto.

* Margem por unidade.

* Diferença entre valores.

* Percentuais e variações.

* Indicadores operacionais.

### 8.3. Cálculo de Percentuais

Também é possível calcular percentuais diretamente em uma consulta.

Exemplo: calcular o percentual de desconto de um produto.


    SELECT
        Produto,
        Preço_Original,
        Preço_Final,
        (Preço_Original - Preço_Final)/ Preço_Original * 100 AS Percentual_Desconto
    
    FROM Produtos;

A fórmula segue a lógica:

Desconto % =  Preço Original - Preço Final/Preço Original * 100

**Atenção:** é necessário tratar situações em que o denominador seja zero, pois uma divisão por zero pode gerar erro.

Uma alternativa é utilizar `NULLIF`:


    SELECT
        Produto,
        Preço_Original,
        Preço_Final,
        ((Preço_Original - Preço_Final)/ NULLIF(Preço_Original, 0)) * 100 AS Percentual_Desconto
    
    FROM Produtos;

A função `NULLIF` retorna `NULL` quando os dois argumentos são iguais. Nesse caso, evita-se a divisão por zero.

A função será aprofundada na seção de funções SQL.

### 8.4. Precisão Numérica e Arredondamento

Operações com números decimais podem produzir resultados com mais casas decimais do que o necessário.

Para controlar a apresentação dos resultados, pode-se utilizar a função `ROUND`.


    SELECT
        Produto,
        ROUND(Preço * 1.10, 2) AS Preço_Reajustado
    
    FROM Produtos;

Nesse exemplo, o resultado será arredondado para duas casas decimais.

A precisão dos cálculos também depende dos tipos de dados utilizados. Para valores financeiros, é recomendável utilizar tipos como `DECIMAL` ou `NUMERIC`, evitando problemas de representação comuns em números de ponto flutuante.

* * *

## 9. Consultas Combinadas

-----------------------

O verdadeiro potencial do SQL começa a aparecer quando diferentes cláusulas são utilizadas em conjunto.

É possível selecionar determinadas colunas, aplicar filtros, calcular valores, ordenar os resultados e limitar a quantidade de registros em uma única consulta.

### 9.1. Exemplo de Consulta Completa

Imagine que uma empresa deseja identificar os dez produtos mais caros das categorias Hardware e Periféricos, considerando apenas produtos com preço superior a R$ 100.


    SELECT
        SKU,
        Produto,
        Categoria,
        Preço,
        ROUND(Preço * 1.10, 2) AS Preço_Reajustado
    
    FROM Produtos
    
    WHERE Categoria IN ('Hardware', 'Periféricos')
        AND Preço > 100
    
    ORDER BY Preço DESC
    
    LIMIT 10;

A consulta realiza as seguintes operações:

1. Recupera os dados da tabela `Produtos`.

2. Seleciona SKU, Produto, Categoria e Preço.

3. Calcula uma nova coluna com reajuste de 10%.

4. Filtra somente produtos das categorias Hardware e Periféricos.

5. Exclui produtos com preço igual ou inferior a R$ 100.

6. Organiza os resultados do maior para o menor preço.

7. Retorna somente os dez primeiros registros.

### 9.2. Outro Exemplo: Análise de Produtos

Considere a necessidade de identificar produtos que contenham a palavra "Gamer" no nome, custem entre R$ 100 e R$ 1.000 e não pertençam à categoria Acessórios.


    SELECT
        SKU,
        Produto,
        Categoria,
        Preço
    
    FROM Produtos
    
    WHERE Produto LIKE '%Gamer%'
        AND Preço BETWEEN 100 AND 1000
        AND Categoria <> 'Acessórios'
    
    ORDER BY Preço DESC;

Esse exemplo demonstra como diferentes operadores podem ser combinados para construir filtros mais específicos.

* * *

## 10. Ordem de Escrita e Ordem Lógica de Execução

-----------------------------------------------

Um dos conceitos mais importantes para compreender SQL é que a ordem em que escrevemos as cláusulas não corresponde necessariamente à ordem em que o banco de dados processa logicamente a consulta.

A estrutura escrita normalmente segue:


    SELECT
    FROM
    WHERE
    GROUP BY
    HAVING
    ORDER BY
    LIMIT

Entretanto, a ordem lógica simplificada de processamento é:

1. `FROM`: identifica a fonte dos dados.

2. `WHERE`: filtra os registros.

3. `GROUP BY`: organiza os registros em grupos.

4. `HAVING`: filtra os grupos.

5. `SELECT`: define as expressões e colunas retornadas.

6. `DISTINCT`: elimina resultados duplicados, quando utilizado.

7. `ORDER BY`: ordena os resultados.

8. `LIMIT` / `OFFSET`: restringe os registros retornados.

Essa ordem é conceitual e representa o processamento lógico da consulta, não necessariamente a sequência física de operações escolhida pelo otimizador do banco de dados.

### 10.1. Por que isso é importante?

Compreender a ordem lógica ajuda a entender por que determinados elementos podem ser utilizados em algumas cláusulas, mas não em outras.

Por exemplo:


    SELECT
        Preço * 1.10 AS Preço_Reajustado
    
    FROM Produtos
    
    WHERE Preço_Reajustado > 100;

Em muitos SGBDs, essa consulta não funciona porque o alias criado no `SELECT` ainda não está disponível durante o processamento lógico do `WHERE`.

A forma correta é:


    SELECT
        Preço * 1.10 AS Preço_Reajustado
    
    FROM Produtos
    
    WHERE Preço * 1.10 > 100;

Outra possibilidade é utilizar uma subconsulta ou CTE para tornar o resultado calculado disponível em uma etapa anterior.

Por outro lado, o alias geralmente pode ser utilizado no `ORDER BY`:


    SELECT
        Produto,
        Preço * 1.10 AS Preço_Reajustado
    
    FROM Produtos
    
    ORDER BY Preço_Reajustado DESC;

Essa diferença é importante para evitar erros e construir consultas mais eficientes.

* * *

## 11. Boas Práticas na Construção de Consultas SQL

------------------------------------------------

A qualidade de uma consulta não depende apenas de seu resultado. Legibilidade, manutenção e eficiência também devem ser consideradas.

### 11.1. Selecione Apenas as Colunas Necessárias

Evite utilizar `SELECT *` em consultas definitivas.

Prefira:


    SELECT
        SKU,
        Produto,
        Preço
    
    FROM Produtos;

Em vez de:


    SELECT *
    
    FROM Produtos;

### 11.2. Utilize Aliases Descritivos

Aliases devem facilitar a compreensão do código.


    SELECT
        Preço * Quantidade AS Valor_Total
    
    FROM Itens_Pedido;

Evite nomes genéricos que não indiquem claramente o significado da informação.

### 11.3. Organize as Condições

Em consultas com múltiplos filtros, organize cada condição em uma linha.


    SELECT
        SKU,
        Produto,
        Categoria,
        Preço
    
    FROM Produtos
    
    WHERE Categoria IN ('Hardware', 'Periféricos')
        AND Preço > 100
        AND Produto IS NOT NULL
    
    ORDER BY Preço DESC;

Essa estrutura facilita a leitura e a identificação de erros.

### 11.4. Tome Cuidado com Valores Nulos

Não presuma que todos os campos estejam preenchidos.

Antes de desenvolver indicadores ou cálculos, avalie a presença de valores nulos e considere como eles devem ser tratados.

### 11.5. Utilize Tipos de Dados Adequados

Garanta que as operações sejam realizadas com tipos compatíveis.

Por exemplo, operações matemáticas devem utilizar campos numéricos, enquanto comparações de datas devem utilizar campos temporais adequados.

### 11.6. Evite Divisões por Zero

Sempre considere a possibilidade de que o denominador de uma operação seja zero.

A utilização de `NULLIF` pode evitar erros nesse cenário.

### 11.7. Utilize Ordenação Quando a Posição dos Registros Importar

Não presuma que o banco de dados retornará os registros em uma ordem específica.

Se a ordem for importante, utilize `ORDER BY`.

### 11.8. Evite Consultas Desnecessariamente Complexas

Procure manter as consultas organizadas e compreensíveis.

Quando uma consulta começar a acumular muitas operações, considere dividir o processo em subconsultas ou CTEs, que serão abordadas posteriormente.

* * *

## 12. Aplicações Práticas em Análise de Dados

-------------------------------------------

Os fundamentos apresentados nesta seção são utilizados constantemente em atividades de análise de dados.

### 12.1. Análise Comercial

Identificação de produtos com maior preço, clientes específicos e pedidos dentro de determinados períodos.

Exemplo:


    SELECT
        Produto,
        Preço
    
    FROM Produtos
    
    WHERE Preço > 500
    
    ORDER BY Preço DESC;

### 12.2. Análise de Vendas

Identificação de pedidos que atendam a determinados critérios de valor.


    SELECT
        ID_Pedido,
        Cliente,
        Valor_Total
    
    FROM Pedidos
    
    WHERE Valor_Total >= 1000
    
    ORDER BY Valor_Total DESC;

### 12.3. Análise de Produtos

Identificação de produtos por características específicas.


    SELECT
        SKU,
        Produto,
        Categoria
    
    FROM Produtos
    
    WHERE Categoria IN ('Hardware', 'Periféricos')
        AND Produto LIKE '%Wireless%';

### 12.4. Exploração de Bases de Dados

Durante a exploração inicial de uma base, consultas simples permitem compreender a estrutura e o conteúdo das tabelas.


    SELECT *
    
    FROM Pedidos
    
    LIMIT 10;

A partir dessa consulta, é possível observar os campos disponíveis, os tipos de informações armazenadas e a estrutura geral dos registros.

* * *

## 13. Resumo dos Principais Comandos

----------------------------------

| Comando       | Finalidade                      | Exemplo                     |
| ------------- | ------------------------------- | --------------------------- |
| `SELECT`      | Selecionar colunas              | `SELECT Produto`            |
| `FROM`        | Definir a tabela                | `FROM Produtos`             |
| `AS`          | Criar um alias                  | `Preço AS Valor`            |
| `WHERE`       | Filtrar registros               | `WHERE Preço > 100`         |
| `AND`         | Combinar condições obrigatórias | `A AND B`                   |
| `OR`          | Combinar condições alternativas | `A OR B`                    |
| `NOT`         | Inverter uma condição           | `NOT A`                     |
| `IN`          | Comparar com uma lista          | `Categoria IN ('A','B')`    |
| `BETWEEN`     | Filtrar intervalos              | `Preço BETWEEN 100 AND 500` |
| `LIKE`        | Buscar padrões textuais         | `Produto LIKE '%Mouse%'`    |
| `IS NULL`     | Identificar valores ausentes    | `Campo IS NULL`             |
| `IS NOT NULL` | Identificar valores preenchidos | `Campo IS NOT NULL`         |
| `ORDER BY`    | Ordenar resultados              | `ORDER BY Preço DESC`       |
| `LIMIT`       | Limitar registros               | `LIMIT 10`                  |
| `OFFSET`      | Ignorar registros iniciais      | `OFFSET 20`                 |

* * *

## 14. Conclusão

-------------

Os fundamentos de SQL representam a base para o desenvolvimento de consultas e análises mais complexas.

O domínio das instruções `SELECT`, `FROM` e `WHERE` permite recuperar informações específicas de grandes bases de dados, enquanto operadores lógicos e de comparação oferecem flexibilidade para construir filtros detalhados.

A utilização de `ORDER BY` e `LIMIT` possibilita organizar e restringir os resultados, facilitando análises exploratórias e identificação de registros relevantes.

Por fim, a criação de colunas calculadas e a combinação de diferentes cláusulas permitem transformar dados armazenados em informações mais úteis para o negócio.

Esses conhecimentos são essenciais para avançar em tópicos como agregações, agrupamentos, relacionamentos entre tabelas, funções SQL e Common Table Expressions (CTEs).

**O objetivo não é apenas saber escrever comandos SQL, mas desenvolver a capacidade de transformar uma necessidade de negócio em uma consulta estruturada, correta e eficiente.**
