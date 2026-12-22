06 - CTEs e Consultas Avançadas
===============================

## 1. Introdução às CTEs

---------------------

CTE (_Common Table Expression_), ou Expressão de Tabela Comum, é um recurso do SQL que permite definir um conjunto de resultados temporário e utilizá-lo dentro de uma consulta.

Uma CTE funciona como uma estrutura intermediária, semelhante a uma tabela temporária lógica, que facilita a organização de consultas complexas.

Em vez de escrever toda a lógica em uma única consulta extensa, podemos dividir o processamento em etapas menores, atribuindo um nome a cada resultado intermediário.

As CTEs são especialmente úteis quando precisamos:

* Organizar consultas complexas.

* Reutilizar resultados intermediários dentro de uma consulta.

* Separar etapas de transformação e análise.

* Combinar diferentes conjuntos de dados.

* Facilitar a leitura e manutenção do código SQL.
  
  ## 2. Estrutura Básica de uma CTE

------------------------------

Uma CTE é definida utilizando a cláusula `WITH`, seguida pelo nome da expressão e pela consulta responsável por gerar seu resultado.

```
**Sintaxe:**
    WITH nome_cte AS (
        SELECT
            coluna1,
            coluna2
        FROM tabela
    )

    SELECT *
    FROM nome_cte;
```

A estrutura possui três partes principais:

1. `WITH`: inicia a definição da CTE.

2. `nome_cte AS`: atribui um nome ao conjunto de resultados.

3. Consulta interna: define os dados que serão disponibilizados pela CTE.

Após sua definição, a CTE pode ser utilizada na consulta principal como se fosse uma tabela.

### 2.1. Exemplo prático

Considere uma tabela chamada `Vendas`, contendo informações sobre as transações comerciais.

| id_venda | vendedor | valor | data_venda |
| -------- | -------- | ----- | ---------- |
| 1        | Ana      | 1500  | 2026-01-10 |
| 2        | Carlos   | 2300  | 2026-01-12 |
| 3        | Ana      | 1800  | 2026-01-15 |
| 4        | Mariana  | 900   | 2026-01-18 |
| 5        | Carlos   | 1200  | 2026-01-20 |

Podemos criar uma CTE para selecionar apenas as vendas acima de 1.000:


    WITH Vendas_Filtradas AS (
        SELECT
            id_venda,
            vendedor,
            valor,
            data_venda
        
        FROM Vendas
        
        WHERE valor > 1000
    )
    SELECT *FROM Vendas_Filtradas;

Nesse exemplo, a CTE `Vendas_Filtradas` contém apenas os registros que atendem à condição definida.

A consulta principal utiliza esse conjunto de dados para retornar o resultado.

## 3. Utilizando CTEs para Organizar Consultas

-------------------------------------------

Uma das principais vantagens das CTEs é permitir a separação de diferentes etapas de uma análise.

Isso evita consultas extensas, com múltiplas subconsultas aninhadas, tornando o código mais simples de compreender.

### 3.1. Exemplo com agregação

Imagine que precisamos identificar o faturamento total de cada vendedor e apresentar somente aqueles que ultrapassaram 3.000 em vendas.

Podemos utilizar uma CTE para calcular o faturamento e uma consulta principal para aplicar o filtro.



```
WITH Faturamento_Vendedor AS (
        SELECT
            vendedor,
            SUM(valor) AS faturamento_total
        
     FROM Vendas
        
     GROUP BY vendedor
 )
SELECT
    vendedor,
    faturamento_total

FROM Faturamento_Vendedor

WHERE faturamento_total > 3000;
```

**Resultado:**

| vendedor | faturamento_total |
| -------- | ----------------- |
| Ana      | 3300              |
| Carlos   | 3500              |

A consulta foi dividida em duas etapas:

1. A CTE calcula o faturamento total por vendedor.

2. A consulta principal seleciona os vendedores que ultrapassaram o valor estabelecido.

Essa estrutura facilita a compreensão da lógica e permite modificar cada etapa com mais facilidade.

## 4. Múltiplas CTEs

-----------------

Uma consulta pode conter mais de uma CTE, permitindo dividir análises complexas em diferentes etapas.

Cada CTE pode representar uma transformação específica, e as expressões podem utilizar os resultados das CTEs definidas anteriormente.

**Sintaxe:**

```
WITH CTE_1 AS (
    SELECT
        ...
        
    FROM tabela1
),

CTE_2 AS (
    SELECT
        ...
    
    FROM tabela2
),

CTE_3 AS (
    SELECT
        ...

    FROM CTE_1
)

SELECT *

FROM CTE_3;
```

As CTEs são separadas por vírgulas e pertencem à mesma cláusula `WITH`.

### 4.1. Exemplo prático com múltiplas CTEs

Imagine que precisamos identificar os vendedores com faturamento superior à média geral de faturamento por vendedor.

Podemos dividir essa análise em duas etapas:

* Calcular o faturamento individual de cada vendedor.

* Calcular a média desses faturamentos e comparar os resultados.
  
  

```
WITH Faturamento_Vendedor AS (
    SELECT
        vendedor,
        SUM(valor) AS faturamento_total
    
    FROM Vendas
   
    GROUP BY vendedor
),

Media_Faturamento AS (
    SELECT
        AVG(faturamento_total) AS media_geral
    
FROM Faturamento_Vendedor
)

SELECT
    fv.vendedor,
    fv.faturamento_total,
    mf.media_geral

FROM Faturamento_Vendedor AS fv

CROSS JOIN Media_Faturamento AS mf

WHERE fv.faturamento_total > mf.media_geral;
```

**Resultado:**

| vendedor | faturamento_total | media_geral |
| -------- | ----------------- | ----------- |
| Ana      | 3300              | 2900        |

Nesse exemplo:

1. `Faturamento_Vendedor` calcula o faturamento de cada vendedor.

2. `Media_Faturamento` calcula a média dos faturamentos individuais.

3. A consulta principal compara cada vendedor com essa média.

O `CROSS JOIN` é utilizado porque a CTE `Media_Faturamento` retorna um único registro, que precisa ser associado a cada vendedor.

## 5. JOIN entre CTEs

------------------

As CTEs também podem ser relacionadas entre si utilizando operações `JOIN`.

Isso é útil quando diferentes etapas da análise produzem conjuntos de dados que precisam ser combinados.

### 5.1. Exemplo prático

Considere duas tabelas:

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

Podemos criar uma CTE para calcular o total de pedidos por cliente e outra para selecionar os clientes cadastrados.

```
WITH Total_Pedidos AS (
    SELECT
        id_cliente,
        SUM(valor) AS valor_total

    FROM Pedidos

    GROUP BY id_cliente
),

Cadastro_Clientes AS (
    SELECT
        id_cliente,
        nome
    
    FROM Clientes
)

SELECT
    cc.nome,
    COALESCE(tp.valor_total, 0) AS valor_total

FROM Cadastro_Clientes AS cc

LEFT JOIN Total_Pedidos AS tp
    ON cc.id_cliente = tp.id_cliente;
```

**Resultado:**

| nome    | valor_total |
| ------- | ----------- |
| Ana     | 430         |
| Carlos  | 320         |
| Mariana | 0           |

Nesse exemplo:

1. `Total_Pedidos` calcula o valor total dos pedidos por cliente.

2. `Cadastro_Clientes` disponibiliza os dados cadastrais.

3. A consulta principal relaciona as duas CTEs.

4. `COALESCE` substitui valores NULL por zero para clientes sem pedidos.

Essa estrutura permite separar o cálculo dos indicadores da etapa de relacionamento entre os dados.

## 6. UNION e UNION ALL

--------------------

As operações `UNION` e `UNION ALL` permitem combinar os resultados de duas ou mais consultas, empilhando seus registros verticalmente.

Diferentemente do `JOIN`, que combina colunas de tabelas relacionadas, o `UNION` combina linhas de consultas diferentes.

Para utilizar essas operações, as consultas precisam respeitar algumas condições:

* Possuir a mesma quantidade de colunas.

* Apresentar colunas em posições correspondentes.

* Possuir tipos de dados compatíveis entre as colunas correspondentes.

### 6.1. UNION

O `UNION` combina os resultados das consultas e elimina linhas duplicadas.

**Sintaxe:**


    SELECT
        coluna1,
        coluna2
    
    FROM tabela1 
    
    UNION 
    
    SELECT
        coluna1,
        coluna2
    
    FROM tabela2;



**Exemplo:**

Imagine duas tabelas com informações de clientes:

**Clientes_2025**

| id_cliente | nome   |
| ---------- | ------ |
| 1          | Ana    |
| 2          | Carlos |

**Clientes_2026**

| id_cliente | nome    |
| ---------- | ------- |
| 2          | Carlos  |
| 3          | Mariana |

```
Consulta:
    SELECT
        id_cliente,
        nome

    FROM Clientes_2025

    UNION

    SELECT
        id_cliente,
        nome

    FROM Clientes_2026;
```

**Resultado:**

| id_cliente | nome    |
| ---------- | ------- |
| 1          | Ana     |
| 2          | Carlos  |
| 3          | Mariana |

O registro de Carlos aparece apenas uma vez, pois o `UNION` elimina linhas duplicadas considerando todas as colunas selecionadas.

### 6.2. UNION ALL

O `UNION ALL` também combina os resultados, mas preserva todas as linhas, inclusive as duplicadas.

```
**Sintaxe:**
    SELECT
        coluna1,
        coluna2

    FROM tabela1

    UNION ALL

    SELECT
        coluna1,
        coluna2

    FROM tabela2;
```

**Resultado do exemplo anterior:**

| id_cliente | nome    |
| ---------- | ------- |
| 1          | Ana     |
| 2          | Carlos  |
| 2          | Carlos  |
| 3          | Mariana |

Nesse caso, Carlos aparece duas vezes porque o `UNION ALL` não elimina duplicidades.

### 6.3. Diferença entre UNION e UNION ALL

| Característica           | UNION            | UNION ALL        |
| ------------------------ | ---------------- | ---------------- |
| Combina resultados       | Sim              | Sim              |
| Elimina duplicidades     | Sim              | Não              |
| Preserva todas as linhas | Não              | Sim              |
| Custo de processamento   | Geralmente maior | Geralmente menor |

**Quando utilizar UNION:**

* Consolidar registros de diferentes fontes sem repetir linhas idênticas.

* Construir listas únicas.

* Combinar bases que podem conter registros duplicados.

**Quando utilizar UNION ALL:**

* Consolidar históricos de diferentes períodos.

* Empilhar bases que precisam preservar todos os registros.

* Evitar o custo adicional de eliminar duplicidades quando isso não é necessário.

É importante lembrar que o `UNION` elimina duplicidades considerando todas as colunas retornadas. Ele não garante a identificação de registros que representam a mesma entidade quando possuem valores diferentes.

## 7. Utilizando UNION com CTEs

----------------------------

As operações `UNION` e `UNION ALL` podem ser utilizadas dentro de CTEs, permitindo consolidar diferentes conjuntos de dados antes de realizar análises.

### 7.1. Exemplo prático

Imagine que uma empresa mantém tabelas separadas para vendas de dois períodos.

```
Podemos consolidar os registros em uma única CTE:
    WITH Vendas_Consolidadas AS (
        SELECT
            id_venda,
            vendedor,
            valor,
            '2025' AS ano

        FROM Vendas_2025

        UNION ALL

        SELECT
            id_venda,
            vendedor,
            valor,
            '2026' AS ano

        FROM Vendas_2026
    )

    SELECT
        ano,
        SUM(valor) AS faturamento_total

    FROM Vendas_Consolidadas

    GROUP BY ano;
```

Nesse exemplo:

1. A primeira consulta seleciona as vendas de 2025.

2. A segunda consulta seleciona as vendas de 2026.

3. O `UNION ALL` consolida os registros.

4. A CTE disponibiliza os dados em uma única estrutura.

5. A consulta principal calcula o faturamento por ano.

Essa abordagem é útil para consolidar dados históricos e realizar análises comparativas.

## 8. Subconsultas e CTEs

----------------------

As subconsultas e as CTEs permitem estruturar consultas que dependem de resultados intermediários.

Apesar de possuírem finalidades semelhantes, apresentam diferenças na organização e na legibilidade do código.

### 8.1. Utilizando subconsulta

    SELECT
    vendedor,
    faturamento_total
    
    FROM (
        SELECT
            vendedor,
            SUM(valor) AS faturamento_total
        
        FROM Vendas
        
        GROUP BY vendedor
    ) AS Resultado
    
    WHERE faturamento_total > 3000;

### 8.2. Utilizando CTE

    WITH Faturamento_Vendedor AS (
    SELECT
        vendedor,
        SUM(valor) AS faturamento_total
    
    FROM Vendas
    
    GROUP BY vendedor
    )
    
    SELECT
        vendedor,
        faturamento_total
    
    FROM Faturamento_Vendedor
    
    WHERE faturamento_total > 3000;

As duas consultas apresentam a mesma lógica e podem produzir o mesmo resultado.

Entretanto, a versão com CTE permite identificar claramente a etapa intermediária, facilitando a leitura e a manutenção.

### 8.3. Quando utilizar cada abordagem?

| Situação                                        | Abordagem recomendada |
| ----------------------------------------------- | --------------------- |
| Consulta simples e pontual                      | Subconsulta           |
| Consulta com várias etapas                      | CTE                   |
| Necessidade de nomear resultados intermediários | CTE                   |
| Lógica reutilizada dentro da mesma instrução    | CTE                   |
| Transformação simples dentro de uma expressão   | Subconsulta           |

A escolha deve considerar a clareza da consulta e as características do banco de dados.

Uma CTE não é automaticamente mais rápida que uma subconsulta. O desempenho depende do SGBD, do otimizador e da estrutura da consulta.

## 9. CTEs Recursivas

------------------

CTEs recursivas são utilizadas quando uma consulta precisa trabalhar com estruturas hierárquicas ou relacionamentos que se repetem em diferentes níveis.

São especialmente úteis para representar estruturas como:

* Hierarquias organizacionais.

* Categorias e subcategorias.

* Estruturas de diretórios.

* Relações entre gestores e subordinados.

* Árvores de dependência.

Uma CTE recursiva possui duas partes principais:

1. **Parte inicial (âncora):** define os registros de partida.

2. **Parte recursiva:** utiliza o resultado anterior para encontrar novos registros.

As duas partes são combinadas por meio de `UNION ALL`.

### 9.1. Exemplo prático

Considere uma tabela de funcionários:

| id_funcionario | nome    | id_gestor |
| -------------- | ------- | --------- |
| 1              | Ana     | NULL      |
| 2              | Carlos  | 1         |
| 3              | Mariana | 1         |
| 4              | Pedro   | 2         |

```
Podemos utilizar uma CTE recursiva para identificar todos os níveis de uma hierarquia.
    WITH RECURSIVE Hierarquia AS (
        SELECT
            id_funcionario,
            nome,
            id_gestor,
            1 AS nivel

        FROM Funcionarios

        WHERE id_gestor IS NULL

        UNION ALL

        SELECT
            f.id_funcionario,
            f.nome,
            f.id_gestor,
            h.nivel + 1
        
        FROM Funcionarios AS f
        
        INNER JOIN Hierarquia AS h
            ON f.id_gestor = h.id_funcionario
    )

    SELECT *

    FROM Hierarquia;
```

**Resultado:**

| id_funcionario | nome    | id_gestor | nível |
| -------------- | ------- | --------- | ----- |
| 1              | Ana     | NULL      | 1     |
| 2              | Carlos  | 1         | 2     |
| 3              | Mariana | 1         | 2     |
| 4              | Pedro   | 2         | 3     |

Nesse exemplo:

1. A parte inicial seleciona Ana, que não possui gestor.

2. A parte recursiva identifica os funcionários cujo gestor já foi encontrado.

3. O processo continua até que não existam novos registros relacionados.

4. A coluna `nivel` indica a profundidade hierárquica.

**Observação:** a sintaxe de CTE recursiva varia entre SGBDs. PostgreSQL e MySQL utilizam `WITH RECURSIVE`, enquanto SQL Server utiliza `WITH` sem a palavra `RECURSIVE`. Também é importante prever mecanismos de controle para evitar recursões infinitas em estruturas com ciclos.

## 10. Boas Práticas ao Trabalhar com CTEs

---------------------------------------

* **Utilize nomes descritivos:** o nome da CTE deve representar claramente o conjunto de dados que ela produz.

* **Separe etapas lógicas:** cada CTE deve ter uma responsabilidade bem definida.

* **Evite fragmentação excessiva:** criar muitas CTEs sem necessidade pode tornar a consulta mais difícil de acompanhar.

* **Verifique a granularidade:** entenda o nível de detalhe de cada resultado intermediário.

* **Atenção às duplicidades:** operações de JOIN e UNION ALL podem aumentar a quantidade de registros.

* **Prefira UNION ALL quando apropriado:** não elimine duplicidades sem necessidade.

* **Valide cada etapa:** execute individualmente a consulta de cada CTE durante o desenvolvimento.

* **Não presuma ganho de desempenho:** CTEs melhoram a organização, mas não garantem execução mais rápida.

* **Conheça as particularidades do SGBD:** recursos como recursão e materialização podem variar entre bancos de dados.
  
  ## 11. Aplicações em Business Intelligence e Análise de Dados

----------------------------------------------------------

As CTEs são bastante úteis na preparação de dados para análises comerciais e gerenciais.

Algumas aplicações práticas:

| Necessidade                 | Aplicação de CTE                                                   |
| --------------------------- | ------------------------------------------------------------------ |
| Faturamento por vendedor    | Agregar vendas em uma CTE e filtrar na consulta principal          |
| Comparação com a média      | Calcular indicadores e médias em etapas separadas                  |
| Consolidação histórica      | Combinar diferentes períodos com UNION ALL                         |
| Análise de clientes         | Calcular movimentações e relacionar com cadastros                  |
| Identificação de desempenho | Separar cálculos e regras de classificação                         |
| Análise hierárquica         | Utilizar CTEs recursivas para percorrer estruturas organizacionais |

Em consultas de maior complexidade, essa organização facilita a manutenção e permite que outras pessoas compreendam a lógica utilizada para construir os indicadores.

## 12. Resumo dos Principais Conceitos

-----------------------------------

| Conceito        | Finalidade                                       |
| --------------- | ------------------------------------------------ |
| WITH            | Iniciar a definição de uma CTE                   |
| CTE             | Criar um conjunto de resultados intermediário    |
| Múltiplas CTEs  | Dividir consultas em diferentes etapas           |
| JOIN entre CTEs | Relacionar resultados intermediários             |
| UNION           | Combinar consultas eliminando duplicidades       |
| UNION ALL       | Combinar consultas preservando todas as linhas   |
| Subconsulta     | Executar uma consulta dentro de outra            |
| CTE recursiva   | Percorrer estruturas hierárquicas ou repetitivas |

## 13. Conclusão

-------------

As CTEs permitem estruturar consultas SQL de maneira modular, organizada e mais fácil de manter.

Seu uso é especialmente importante quando uma análise envolve diferentes etapas de transformação, agregação, relacionamento e consolidação de informações.

Além das CTEs tradicionais, compreender operações como `UNION`, `UNION ALL` e CTEs recursivas amplia as possibilidades de construção de consultas mais complexas.

Dominar esses recursos representa um avanço na capacidade de desenvolver análises SQL mais robustas, organizadas e compreensíveis.
