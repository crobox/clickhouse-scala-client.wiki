# DSL Functionality overview

### Version
Scala DSL v0.5.1

Clickhouse v1.1.54380

## Intro

Below is a list of categories of functionalities offered by the `ClickHouse SQL` language. 

For each category a link to a detail page is provided, as well as an indication of the coverage of the DSL for this functionality.

## Queries

| Functionality              | DSL Doc | Clickhouse Doc                                                   | Supported    | Comments                                                                                      |
|----------------------------|---------|------------------------------------------------------------------|--------------|-----------------------------------------------------------------------------------------------|
| SELECT                     |         | [Doc](https://clickhouse.yandex/docs/en/query_language/queries/#select) | Yes          |                                                                                               |
| - DISTINCT                 |         |                                                                  | Yes          |                                                                                               |
| - FROM                     |         |                                                                  | Yes          |                                                                                               |
| - FINAL                    |         |                                                                  | Yes          |                                                                                               |
| - ARRAY JOIN               |         |                                                                  | No           | Supported as a column operator [link]                                                         |
| - JOIN                     |         |                                                                  | Yes          | With the exception of GLOBAL JOIN                                                             |
| - PREWHERE                 |         |                                                                  | No           | Low hanging fruit                                                                             |
| - WHERE                    |         |                                                                  | Yes          |                                                                                               |
| - GROUP BY                 |         |                                                                  | Yes          |                                                                                               |
| - HAVING                   |         |                                                                  | Yes          |                                                                                               |
| - ORDER BY                 |         |                                                                  | Yes          |                                                                                               |
| - LIMIT                    |         |                                                                  | Yes          |                                                                                               |
| - LIMIT n BY               |         |                                                                  | No           |                                                                                               |
| - UNION ALL                |         |                                                                  | Yes          |                                                                                               |
| - INTO OUTFILE             |         |                                                                  | No           |                                                                                               |
| - FORMAT                   |         |                                                                  | Yes          |                                                                                               |
| - SELECT … IN …            |         |                                                                  | No           |                                                                                               |
| INSERT                     |         |                                                                  | See comments | Experimental, with a hardwired dependency on Spray JSON                                       |
| CREATE DATABASE            |         |                                                                  | Yes          |                                                                                               |
| CREATE TABLE               |[Doc](https://github.com/crobox/clickhouse-scala-client/wiki/Table-Schema-Definition#generating-create-statements)|                                                                  | Yes          |Currently doesnt use the DSL tokenizer, but depends on .toString(), will be changed in the future|
| CREATE VIEW                |         |                                                                  | No           |                                                                                               |
| ATTACH                     |         |                                                                  | No           |                                                                                               |
| DROP                       |         |                                                                  | No           |                                                                                               |
| DETACH                     |         |                                                                  | No           |                                                                                               |
| RENAME                     |         |                                                                  | No           |                                                                                               |
| ALTER                      |         |                                                                  | Yes          |                                                                                               |
| SHOW DATABASES/TABLES etc. |         |                                                                  | No           |                                                                                               |
| DESCRIBE TABLE             |         |                                                                  | No           |                                                                                               |
| EXISTS                     |         |                                                                  | No           |                                                                                               |
| USE                        |         |                                                                  | See comments | Not needed. We choose to define the database trough an implicit val` in the clickhouse client |
| SET                        |         |                                                                  | No           |                                                                                               |
| OPTIMIZE                   |         |                                                                  | No           |                                                                                               |
| KILL QUERY                 |         |                                                                  | No           |                                                                                               |

## Operators

| Functionality                         | DSL Doc | Clickhouse Doc | Supported | Comments                                |
|---------------------------------------|---------|----------------|-----------|-----------------------------------------|
| Access operators                      |         |[Doc](https://clickhouse.yandex/docs/en/operators/)                | No        |                                         |
| Numeric negation operator             |         |                | No        |                                         |
| Multiplication and division operators |         |                | No        |                                         |
| Addition and subtraction operators    |         |                | No        |                                         |
| Comparison operators                  |         |                | Partly    | NOT LIKE and BETWEEN are note supported |
| Operators for working with data sets  |         |                | Partly    | The `GLOBAL` variants are not supported |
| Logical negation operator             |         |                | No        |                                         |
| Logical AND operator                  |         |                | Yes       |                                         |
| Logical OR operator                   |         |                | Yes       |                                         |
| Conditional operator                  |         |                | No        |                                         |
| Conditional expression                |         |                | Yes       |                                         |
| Concatenation operator                |         |                | No        |                                         |
| Lambda creation operator              |         |                | No        |                                         |
| Array creation operator               |         |                | No        |                                         |
| Tuple creation operator               |         |                | Yes       |                                         |

## Column functions

| Functionality                                          | DSL Doc | Clickhouse Doc | Supported | Comments                                                                            |
|--------------------------------------------------------|---------|----------------|-----------|-------------------------------------------------------------------------------------|
| Arithmetic functions                                   |         | [Doc](https://clickhouse.yandex/docs/en/functions/)            | No        | We currently (only) support the native operators                                    |
| Comparison functions                                   |         |                | Yes       |                                                                                     |
| Logical functions                                      |         |                | Partly    | AND & OR supported                                                                  |
| Type conversion functions                              |         |                | Yes       |                                                                                     |
| Functions for working with dates and times             |         |                | No        | The DSL offers a `timeseries` function to group results by a custom interval [link] |
| Functions for working with strings                     |         |                | No        |                                                                                     |
| Functions for searching strings                        |         |                | No        |                                                                                     |
| Functions for searching and replacing in strings       |         |                | No        |                                                                                     |
| Conditional functions                                  |         |                | No        |                                                                                     |
| Mathematical functions                                 |         |                | No        |                                                                                     |
| Rounding functions                                     |         |                | No        |                                                                                     |
| Functions for working with arrays                      |         |                | Partly    | Only the aggregate functions are currently supported                                |
| Functions for splitting and merging strings and arrays |         |                | No        |                                                                                     |
| Bit functions                                          |         |                | No        |                                                                                     |
| Hash functions                                         |         |                | No        |                                                                                     |
| Functions for generating pseudo-random numbers         |         |                | No        |                                                                                     |
| Encoding functions                                     |         |                | Partly    | lowerUTF8 is implemented                                                            |
| Functions for working with URLs                        |         |                | No        |                                                                                     |
| Functions for working with IP addresses                |         |                | No        |                                                                                     |
| Functions for working with JSON.                       |         |                | No        |                                                                                     |
| Higher-order functions                                 |         |                | No        |                                                                                     |
| Other functions                                        |         |                | No        |                                                                                     |
| Functions for working with external dictionaries       |         |                | No        | Not planning to add this to the DSL                                                 |
| Functions for working with Yandex.Metrica dictionaries |         |                | No        | Not planning to add this to the DSL                                                 |
| Functions for implementing the IN operator             |         |                | Yes       |                                                                                     |
| arrayJoin function                                     |         |                | Yes       |                                                                                     |

## Aggregation Functions

| Functionality                  | DSL Doc | Clickhouse Doc | Supported | Comments |
|--------------------------------|---------|----------------|-----------|----------|
| Aggregate functions            |         | [Doc](https://clickhouse.yandex/docs/en/agg_functions/)| Yes       |          |
| Aggregate function combinators |         |                | Yes       |          |
| Parametric aggregate functions |         |                | No        |          |