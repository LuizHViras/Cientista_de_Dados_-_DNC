05 - Funções SQL e Manipulação de Dados
=======================================

## 1. Introdução às Funções SQL

----------------------------

As funções SQL permitem realizar operações sobre os valores armazenados nas colunas de uma tabela, possibilitando transformar, formatar, calcular e tratar informações diretamente durante a execução de uma consulta.

Elas são especialmente úteis quando os dados precisam ser preparados antes de serem utilizados em análises, relatórios ou dashboards.

Algumas aplicações comuns incluem:

* Padronizar nomes e textos.

* Extrair partes específicas de uma informação.

* Realizar cálculos matemáticos.

* Manipular datas e períodos.

* Tratar valores ausentes ou nulos.

* Converter valores entre diferentes tipos de dados.

As funções podem ser utilizadas em diferentes partes de uma consulta, como `


    SELECT
        EXTRACT(YEAR FROM data_pedido) AS ano,
        EXTRACT(MONTH FROM data_pedido) AS mes,
        EXTRACT(DAY FROM data_pedido) AS dia
    
    FROM Pedidos;`, `WHERE`, `ORDER BY` e `GROUP BY`, respeitando as regras de cada banco de dados.

## 2. Funções de Texto (String Functions)

--------------------------------------

As funções de texto permitem manipular valores armazenados em colunas do tipo textual, como nomes, descrições, códigos e categorias.

São frequentemente utilizadas para padronização, limpeza e extração de informações.

### 2.1. UPPER e LOWER

As funções `UPPER` e `LOWER` convertem textos para letras maiúsculas e minúsculas, respectivamente.

**Sintaxe:**


    SELECT
        UPPER(nome) AS nome_maiusculo,
        LOWER(nome) AS nome_minusculo
    
    FROM Clientes;

**Exemplo:**

| nome original | UPPER        | LOWER        |
| ------------- | ------------ | ------------ |
| Ana Silva     | ANA SILVA    | ana silva    |
| Carlos Souza  | CARLOS SOUZA | carlos souza |
| Mariana Lima  | MARIANA LIMA | mariana lima |

**Aplicações:**

* Padronização de textos.

* Comparação de informações com diferentes capitalizações.

* Preparação de dados para agrupamentos e análises.

### 2.2. TRIM, LTRIM e RTRIM

Essas funções removem espaços em branco de textos.

* `TRIM`: remove espaços no início e no final.

* `LTRIM`: remove espaços à esquerda.

* `RTRIM`: remove espaços à direita.

**Sintaxe:**


    SELECT
        TRIM(nome) AS nome_tratado,
        LTRIM(nome) AS nome_sem_espaco_esquerdo,
        RTRIM(nome) AS nome_sem_espaco_direito
    
    FROM Clientes;

**Exemplo:**

| Valor original | TRIM        |
| -------------- | ----------- |
| " Ana Silva "  | "Ana Silva" |
| " Carlos "     | "Carlos"    |

**Aplicações:**

* Remover espaços desnecessários.

* Padronizar cadastros.

* Evitar inconsistências em comparações e relacionamentos.

### 2.3. LENGTH e CHAR_LENGTH

As funções `LENGTH` e `CHAR_LENGTH` permitem identificar o tamanho de uma informação textual.

A diferença entre elas depende do SGBD: `LENGTH` pode retornar o tamanho em bytes, enquanto `CHAR_LENGTH` retorna a quantidade de caracteres.

**Sintaxe:**


    SELECT
        nome,
        LENGTH(nome) AS tamanho_bytes,
        CHAR_LENGTH(nome) AS quantidade_caracteres
    
    FROM Clientes;

Essa diferença é relevante em bancos de dados que utilizam codificações com caracteres de tamanho variável, especialmente em textos com acentos e caracteres especiais.

**Aplicações:**

* Validar o tamanho de códigos e identificadores.

* Identificar informações incompletas.

* Verificar inconsistências em campos textuais.

### 2.4. SUBSTRING

A função `SUBSTRING` permite extrair uma parte específica de um texto, a partir de uma posição inicial e de uma quantidade de caracteres.

**Sintaxe:**


    SELECT
        SUBSTRING(codigo_produto, 1, 3) AS prefixo
    
    FROM Produtos;

Nesse exemplo, são extraídos os três primeiros caracteres do código.

**Exemplo:**

| codigo_produto | prefixo |
| -------------- | ------- |
| ELE00125       | ELE     |
| INF00230       | INF     |
| MOB00410       | MOB     |

**Aplicações:**

* Extrair prefixos de códigos.

* Separar partes de identificadores.

* Identificar categorias representadas em códigos estruturados.

### 2.5. CONCAT

A função `CONCAT` permite unir dois ou mais valores em uma única informação textual.

**Sintaxe:**


    SELECT
        CONCAT(nome, ' ', sobrenome) AS nome_completo
    
    FROM Clientes;

**Exemplo:**

| nome   | sobrenome | nome_completo |
| ------ | --------- | ------------- |
| Ana    | Silva     | Ana Silva     |
| Carlos | Souza     | Carlos Souza  |

**Aplicações:**

* Construção de nomes completos.

* Combinação de códigos.

* Criação de identificadores textuais.

O tratamento de valores NULL em concatenações pode variar conforme o SGBD e a função utilizada.

### 2.6. REPLACE

A função `REPLACE` substitui ocorrências de um determinado trecho de texto por outro.

**Sintaxe:**


    SELECT
        REPLACE(telefone, '-', '') AS telefone_tratado
    
    FROM Clientes;

**Exemplo:**

| telefone original | telefone tratado |
| ----------------- | ---------------- |
| 1198765-4321      | 11987654321      |
| 1191234-5678      | 11912345678      |

**Aplicações:**

* Remover caracteres de códigos e telefones.

* Padronizar formatos textuais.

* Substituir abreviações e termos inconsistentes.

### 2.7. UPPER, LOWER e TRIM em conjunto

As funções podem ser combinadas para realizar transformações mais completas.


    SELECT
        UPPER(TRIM(nome)) AS nome_padronizado
    
    FROM Clientes;

Nesse exemplo, os espaços externos são removidos e o texto é convertido para letras maiúsculas.

A combinação de funções é especialmente útil em processos de limpeza e padronização de dados.

## 3. Funções Numéricas (Numeric Functions)

----------------------------------------

As funções numéricas permitem realizar operações matemáticas e transformar valores armazenados em colunas numéricas.

São utilizadas em cálculos financeiros, análises comerciais, indicadores e preparação de dados.

### 3.1. ROUND

A função `ROUND` arredonda um número para uma quantidade determinada de casas decimais.

**Sintaxe:**


    SELECT
        ROUND(preco, 2) AS preco_arredondado
    
    FROM Produtos;

**Exemplo:**

| preço original | ROUND(preço, 2) |
| -------------- | --------------- |
| 19.456         | 19.46           |
| 35.123         | 35.12           |
| 12.999         | 13.00           |

**Aplicações:**

* Formatação de valores monetários.

* Apresentação de indicadores.

* Arredondamento de resultados matemáticos.

### 3.2. CEIL / CEILING

A função `CEIL` ou `CEILING` arredonda um número para o próximo inteiro superior.

**Sintaxe:**


    SELECT
        CEIL(quantidade / 10.0) AS grupos_necessarios
    
    FROM Estoque;

**Exemplo:**

| valor | CEIL |
| ----- | ---- |
| 2.1   | 3    |
| 5.7   | 6    |
| 8.0   | 8    |

**Aplicações:**

* Cálculo de quantidades mínimas de embalagens.

* Estimativas de capacidade.

* Arredondamentos que exigem valores inteiros superiores.

### 3.3. FLOOR

A função `FLOOR` arredonda um número para o inteiro inferior.

**Sintaxe:**


    SELECT
        FLOOR(preco) AS preco_inteiro
    
    FROM Produtos;

**Exemplo:**

| valor | FLOOR |
| ----- | ----- |
| 2.9   | 2     |
| 5.7   | 5     |
| 8.0   | 8     |

**Aplicações:**

* Conversão de valores para unidades inteiras inferiores.

* Cálculo de quantidades completas.

* Análises que não permitem arredondamento para cima.

### 3.4. ABS

A função `ABS` retorna o valor absoluto de um número, removendo seu sinal negativo.

**Sintaxe:**


    SELECT
        ABS(variacao) AS variacao_absoluta
    
    FROM Resultados;

**Exemplo:**

| variação original | ABS |
| ----------------- | --- |
| -15               | 15  |
| 20                | 20  |
| -8                | 8   |

**Aplicações:**

* Calcular diferenças sem considerar o sentido da variação.

* Identificar a magnitude de desvios.

* Comparar distâncias entre valores.

É importante lembrar que o valor absoluto elimina a informação sobre a direção da variação. Portanto, não deve substituir o valor original quando o sinal for relevante para a análise.

### 3.5. MOD

A função `MOD` retorna o resto de uma divisão.

**Sintaxe:**


    SELECT
        MOD(numero, 2) AS resto
    
    FROM Numeros;

**Exemplo:**

| número | MOD(número, 2) |
| ------ | -------------- |
| 4      | 0              |
| 7      | 1              |
| 10     | 0              |

**Aplicações:**

* Identificar números pares e ímpares.

* Distribuir registros em grupos.

* Criar regras baseadas em divisibilidade.

A sintaxe pode variar entre SGBDs. Alguns permitem utilizar o operador `%` no lugar de `MOD`.

## 4. Funções de Data e Hora (Date and Time Functions)

---------------------------------------------------

As funções de data e hora permitem extrair informações temporais, realizar cálculos entre datas e manipular períodos.

São fundamentais para análises históricas, acompanhamento de indicadores e construção de séries temporais.

### 4.1. CURRENT_DATE e CURRENT_TIMESTAMP

Essas funções retornam informações relacionadas à data e ao horário atuais.

* `CURRENT_DATE`: retorna a data atual.

* `CURRENT_TIMESTAMP`: retorna a data e o horário atuais.

**Sintaxe:**


    SELECT
        CURRENT_DATE AS data_atual,
        CURRENT_TIMESTAMP AS data_hora_atual;

**Aplicações:**

* Comparar datas de movimentações com a data atual.

* Identificar registros recentes.

* Calcular períodos desde a ocorrência de um evento.

O comportamento relacionado ao fuso horário depende do SGBD e de suas configurações.

### 4.2. EXTRACT

A função `EXTRACT` permite extrair componentes específicos de uma data ou horário.

Entre os componentes mais utilizados estão:

* YEAR: ano.

* MONTH: mês.

* DAY: dia.

* HOUR: hora.

* MINUTE: minuto.

* SECOND: segundo.

**Sintaxe:**


    SELECT
        EXTRACT(YEAR FROM data_pedido) AS ano,
        EXTRACT(MONTH FROM data_pedido) AS mes,
        EXTRACT(DAY FROM data_pedido) AS dia
    
    FROM Pedidos;

**Exemplo:**

| data_pedido | ano  | mês | dia |
| ----------- | ---- | --- | --- |
| 2026-03-15  | 2026 | 3   | 15  |
| 2026-04-20  | 2026 | 4   | 20  |
| 2026-05-08  | 2026 | 5   | 8   |

**Aplicações:**

* Análises por ano, mês e dia.

* Identificação de sazonalidade.

* Construção de indicadores temporais.

### 4.3. DATE_TRUNC

A função `DATE_TRUNC` permite reduzir uma data ou horário ao início de determinado período, como ano, mês, semana ou dia.

**Sintaxe:**


    SELECT
        DATE_TRUNC('month', data_pedido) AS mes_referencia
    
    FROM Pedidos;

**Exemplo:**

| data original | DATE_TRUNC('month', data original) |
| ------------- | ---------------------------------- |
| 2026-03-15    | 2026-03-01                         |
| 2026-03-22    | 2026-03-01                         |
| 2026-04-10    | 2026-04-01                         |

**Aplicações:**

* Agrupar informações por período.

* Padronizar datas de referência.

* Construir análises mensais e anuais.

A função e seus argumentos podem variar conforme o banco de dados.

### 4.4. DATEDIFF

A função `DATEDIFF` permite calcular a diferença entre duas datas.

A sintaxe e a unidade de cálculo variam entre os SGBDs.

**Exemplo de sintaxe no SQL Server:**


    SELECT
        DATEDIFF(DAY, data_inicio, data_fim) AS dias_decorridos
    
    FROM Contratos;

**Exemplo:**

| data_inicio | data_fim   | dias decorridos |
| ----------- | ---------- | --------------- |
| 2026-03-01  | 2026-03-10 | 9               |
| 2026-04-05  | 2026-04-20 | 15              |

**Aplicações:**

* Calcular tempo entre eventos.

* Medir duração de contratos.

* Identificar atrasos.

* Analisar tempo de atendimento.

Atenção: no SQL Server, `DATEDIFF` calcula a quantidade de limites de unidade temporal atravessados, e não necessariamente uma duração exata em horas ou segundos. Outros SGBDs possuem implementações diferentes.

### 4.5. DATEADD

A função `DATEADD`, utilizada no SQL Server, permite adicionar ou subtrair intervalos de tempo de uma data.

**Sintaxe:**


    SELECT
        DATEADD(DAY, 30, data_pedido) AS data_futura
    
    FROM Pedidos;

**Exemplo:**

| data_pedido | data futura |
| ----------- | ----------- |
| 2026-03-01  | 2026-03-31  |
| 2026-04-10  | 2026-05-10  |

**Aplicações:**

* Calcular vencimentos.

* Projetar datas futuras.

* Criar períodos de análise.

* Calcular prazos.

A função equivalente em outros bancos de dados pode possuir sintaxe diferente.

### 4.6. TO_CHAR

A função `TO_CHAR`, disponível em bancos como PostgreSQL e Oracle, permite formatar datas e números como texto.

**Sintaxe:**


    SELECT
        TO_CHAR(data_pedido, 'DD/MM/YYYY') AS data_formatada
    
    FROM Pedidos;

**Exemplo:**

| data original | data formatada |
| ------------- | -------------- |
| 2026-03-15    | 15/03/2026     |
| 2026-04-20    | 20/04/2026     |

**Aplicações:**

* Formatar datas para apresentação.

* Construir rótulos de períodos.

* Preparar informações para relatórios.

É importante lembrar que `TO_CHAR` transforma o resultado em texto. Para cálculos e comparações temporais, normalmente é melhor manter o tipo de dado original.

## 5. Conversão de Tipos de Dados

------------------------------

Em SQL, diferentes tipos de dados possuem características e operações próprias.

A conversão de tipos permite transformar um valor de um tipo para outro, possibilitando operações e comparações adequadas.

### 5.1. CAST

A função `CAST` converte um valor para um tipo de dado especificado.

**Sintaxe:**


    SELECT
        CAST(valor AS DECIMAL(10, 2)) AS valor_decimal
    
    FROM Vendas;

**Exemplo:**

| valor original | CAST para DECIMAL(10,2) |
| -------------- | ----------------------- |
| 150            | 150.00                  |
| 275.5          | 275.50                  |
| 99.99          | 99.99                   |

**Aplicações:**

* Converter textos em números.

* Ajustar a precisão de valores decimais.

* Converter informações para tipos de data.

* Padronizar tipos utilizados em cálculos.

### 5.2. CONVERT

A função `CONVERT`, disponível em SGBDs como SQL Server, também permite converter valores entre diferentes tipos de dados.

**Sintaxe:**


    SELECT
        CONVERT(DECIMAL(10, 2), valor) AS valor_decimal
    
    FROM Vendas;

Em alguns bancos, a função também permite especificar estilos de formatação, especialmente para conversões envolvendo datas.

### 5.3. Cuidados com conversões

Conversões inadequadas podem gerar erros ou perda de informação.

Exemplos de situações problemáticas:

* Converter textos que contêm letras para números.

* Converter números decimais para inteiros e perder casas decimais.

* Interpretar datas em formatos diferentes.

* Converter valores monetários sem considerar precisão e escala.

Sempre verifique se os dados de origem são compatíveis com o tipo de destino.

## 6. Tratamento de Valores NULL

-----------------------------

O valor `NULL` representa a ausência de um valor definido.

Ele não deve ser confundido com zero, texto vazio ou qualquer outro valor específico.

O tratamento adequado de NULL é essencial para evitar resultados incorretos em consultas e cálculos.

### 6.1. IS NULL e IS NOT NULL

Para verificar se uma coluna possui valores NULL, utiliza-se `IS NULL`.

Para identificar valores preenchidos, utiliza-se `IS NOT NULL`.

**Sintaxe:**


    SELECT *
    
    FROM Clientes
    
    WHERE telefone IS NULL;

Para identificar registros com telefone preenchido:


    SELECT *
    
    FROM Clientes
    
    WHERE telefone IS NOT NULL;

Não se deve utilizar `= NULL` ou `<> NULL`, pois comparações convencionais não funcionam dessa maneira com valores NULL.

### 6.2. COALESCE

A função `COALESCE` retorna o primeiro valor não NULL de uma lista de expressões.

**Sintaxe:**


    SELECT
        nome,
        COALESCE(telefone, 'Não informado') AS telefone
    
    FROM Clientes;

**Exemplo:**

| nome    | telefone original | resultado     |
| ------- | ----------------- | ------------- |
| Ana     | 11987654321       | 11987654321   |
| Carlos  | NULL              | Não informado |
| Mariana | 11912345678       | 11912345678   |

Também pode ser utilizada com múltiplas alternativas:


    SELECT
        COALESCE(telefone_celular, telefone_comercial, telefone_residencial) AS telefone_contato
    
    FROM Clientes;

Nesse exemplo, a consulta retorna o primeiro telefone disponível.

**Aplicações:**

* Substituir valores ausentes.

* Definir valores alternativos.

* Priorizar diferentes fontes de informação.

### 6.3. NULLIF

A função `NULLIF` compara duas expressões e retorna NULL quando elas são iguais. Caso contrário, retorna o primeiro valor.

**Sintaxe:**


    SELECT
        NULLIF(quantidade, 0) AS quantidade_tratada
    
    FROM Estoque;

Nesse exemplo, quantidades iguais a zero serão convertidas em NULL.

**Aplicação comum: evitar divisão por zero**


    SELECT
        valor_total / NULLIF(quantidade, 0) AS valor_medio
    
    FROM Vendas;

Quando `quantidade` for zero, o denominador será NULL, evitando uma divisão por zero.

O resultado será NULL nesses casos, o que deve ser considerado na interpretação da análise.

### 6.4. Impacto do NULL em operações

Valores NULL podem afetar comparações, cálculos e funções.

Exemplo:


    SELECT    
        preco * quantidade AS valor_total
    
    FROM Produtos;

Se `preco` ou `quantidade` for NULL, o resultado da multiplicação também será NULL.

É possível utilizar `COALESCE` para definir um valor alternativo, mas essa substituição deve fazer sentido para a regra de negócio.


    SELECT
        COALESCE(preco, 0) * quantidade AS valor_total
    
    FROM Produtos;

Nesse caso, valores de preço ausentes serão tratados como zero. Isso não significa que essa seja sempre a decisão correta: um preço desconhecido não necessariamente equivale a um preço gratuito.

## 7. Combinação de Funções

------------------------

As funções SQL podem ser combinadas para realizar transformações mais complexas em uma única consulta.

Exemplo:


    SELECT
        UPPER(TRIM(nome)) AS nome_padronizado,
        ROUND(preco, 2) AS preco_formatado,
        EXTRACT(YEAR FROM data_venda) AS ano_venda,
        COALESCE(categoria, 'Sem categoria') AS categoria_tratada
    
    FROM Vendas;

Nesse exemplo, a consulta:

1. Remove espaços externos e converte o nome para maiúsculas.

2. Arredonda o preço para duas casas decimais.

3. Extrai o ano da data de venda.

4. Substitui categorias ausentes por uma descrição alternativa.

A combinação de funções permite realizar diferentes etapas de transformação diretamente no SQL.

## 8. Funções e Manipulação de Dados em Análises

---------------------------------------------

As funções SQL são importantes para preparar informações antes de sua utilização em indicadores e relatórios.

Algumas aplicações práticas:

| Necessidade                     | Funções possíveis   |
| ------------------------------- | ------------------- |
| Padronizar nomes                | UPPER, LOWER, TRIM  |
| Extrair partes de códigos       | SUBSTRING           |
| Remover caracteres              | REPLACE             |
| Unir informações textuais       | CONCAT              |
| Arredondar valores              | ROUND               |
| Calcular diferenças absolutas   | ABS                 |
| Identificar períodos            | EXTRACT, DATE_TRUNC |
| Calcular intervalos entre datas | DATEDIFF            |
| Converter tipos                 | CAST, CONVERT       |
| Substituir valores ausentes     | COALESCE            |
| Evitar divisão por zero         | NULLIF              |

Essas transformações são frequentemente utilizadas na preparação de bases para análises de desempenho, estudos comerciais, acompanhamento de carteiras e construção de dashboards.

## 9. Boas Práticas

----------------

* **Conheça o tipo de dado:** verifique se a coluna é textual, numérica, temporal ou de outro tipo.

* **Evite conversões desnecessárias:** mantenha os tipos originais sempre que possível.

* **Cuidado com a precisão:** arredondamentos podem alterar resultados financeiros e estatísticos.

* **Trate NULL com critério:** valores ausentes não devem ser substituídos automaticamente por zero.

* **Conheça o SGBD:** funções e sintaxes podem variar entre PostgreSQL, SQL Server, MySQL, Oracle e outros bancos.

* **Evite transformar dados sem necessidade:** funções aplicadas diretamente em colunas utilizadas em filtros podem prejudicar o aproveitamento de índices, dependendo do banco e do plano de execução.

* **Priorize a consistência:** padronize informações de maneira uniforme para evitar divergências nas análises.

* **Valide os resultados:** compare os valores originais e transformados para garantir que as operações produziram o resultado esperado.
  
  ## 10. Resumo das Principais Funções

---------------------------------

| Categoria | Função               | Finalidade                                     |
| --------- | -------------------- | ---------------------------------------------- |
| Texto     | UPPER                | Converter para maiúsculas                      |
| Texto     | LOWER                | Converter para minúsculas                      |
| Texto     | TRIM                 | Remover espaços externos                       |
| Texto     | LENGTH / CHAR_LENGTH | Medir tamanho do texto                         |
| Texto     | SUBSTRING            | Extrair parte de um texto                      |
| Texto     | CONCAT               | Unir textos                                    |
| Texto     | REPLACE              | Substituir trechos de texto                    |
| Numérica  | ROUND                | Arredondar valores                             |
| Numérica  | CEIL / CEILING       | Arredondar para cima                           |
| Numérica  | FLOOR                | Arredondar para baixo                          |
| Numérica  | ABS                  | Retornar valor absoluto                        |
| Numérica  | MOD                  | Retornar o resto da divisão                    |
| Data      | CURRENT_DATE         | Retornar a data atual                          |
| Data      | CURRENT_TIMESTAMP    | Retornar data e horário atuais                 |
| Data      | EXTRACT              | Extrair componentes de uma data                |
| Data      | DATE_TRUNC           | Reduzir uma data ao início de um período       |
| Data      | DATEDIFF             | Calcular diferenças entre datas                |
| Data      | DATEADD              | Adicionar ou subtrair intervalos               |
| Data      | TO_CHAR              | Formatar datas e números como texto            |
| Conversão | CAST                 | Converter tipos de dados                       |
| Conversão | CONVERT              | Converter tipos de dados                       |
| NULL      | IS NULL              | Identificar valores ausentes                   |
| NULL      | IS NOT NULL          | Identificar valores preenchidos                |
| NULL      | COALESCE             | Retornar o primeiro valor não NULL             |
| NULL      | NULLIF               | Retornar NULL quando dois valores forem iguais |

## 11. Conclusão

-------------

As funções SQL ampliam as possibilidades de manipulação e transformação dos dados, permitindo que informações sejam padronizadas, calculadas e tratadas diretamente nas consultas.

Dominar essas funções é fundamental para trabalhar com bases de dados que apresentam diferentes formatos, inconsistências e valores ausentes.

Além de conhecer a sintaxe, é importante compreender o comportamento de cada função, suas limitações e as particularidades do SGBD utilizado.

Esses conhecimentos formam uma base importante para a construção de consultas mais completas, análises confiáveis e processos eficientes de preparação de dados.
