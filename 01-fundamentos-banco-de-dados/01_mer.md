# Modelo Entidade-Relacionamento (MER)

## O que é o MER?

O Modelo Entidade-Relacionamento (MER) é utilizado para representar, de forma conceitual, os dados necessários para um sistema e os relacionamentos existentes entre eles.

Antes de criar tabelas em um banco de dados, é importante compreender quais informações precisam ser armazenadas e como elas se relacionam.

---

## Entidade

Uma entidade representa um elemento relevante do mundo real sobre o qual precisamos armazenar informações.

Exemplos:

- Cliente
- Produto
- Pedido
- Funcionário
- Aluno

Em um sistema de vendas, por exemplo, `CLIENTE` e `PEDIDO` podem ser entidades.

---

## Atributo

Os atributos representam as características de uma entidade.

Exemplo:

### CLIENTE

- id_cliente
- nome
- email
- telefone

Nesse caso, `nome`, `email` e `telefone` são informações que descrevem um cliente.

---

## Relacionamento

Um relacionamento representa a associação existente entre duas ou mais entidades.

Exemplo:

CLIENTE realiza PEDIDO.

Podemos representar conceitualmente:

CLIENTE → realiza → PEDIDO

Isso significa que os dados de clientes e pedidos não estão isolados: existe uma relação entre eles.

---

## Exemplo prático

Considere um sistema simples de vendas.

### Entidades

**CLIENTE**

- id_cliente
- nome
- email

**PEDIDO**

- id_pedido
- data_pedido
- valor_total

### Relacionamento

Um cliente pode realizar vários pedidos.

CLIENTE → realiza → PEDIDO

Esse relacionamento posteriormente poderá ser representado no banco de dados utilizando chaves primárias e estrangeiras.

---

## Por que modelar antes de criar o banco?

A modelagem ajuda a:

- identificar quais dados precisam ser armazenados;
- reduzir duplicidade de informações;
- definir relacionamentos entre os dados;
- organizar as regras do negócio;
- facilitar a criação das tabelas;
- reduzir erros na estrutura do banco de dados.

---

## Resumo

O MER responde principalmente a três perguntas:

1. Quais elementos precisam ser armazenados?
2. Quais características esses elementos possuem?
3. Como esses elementos se relacionam?

Depois da modelagem conceitual, essas estruturas podem ser transformadas em tabelas de um banco de dados relacional.