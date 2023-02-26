# Documentação de rotas da API

Documento de especificação das rotas da API. Esse documento serve para que pessoas que queiram utilizar a API possam fazê-lo sem dificuldade, entendendo facilmente os parâmetros existentes de cada requisição, a descrição de cada rota e o tipo de dado que esta retorna.

## Índice

### Turmas ofertadas

* #### [Extração](#extração-de-turmas-ofertadas)
* #### [Recuperação](#recuperação-de-turmas-ofertadas)
* #### [Exclusão](#exclusão-de-turmas-ofertadas)

### Histórico

* #### [Extração](#extração-de-histórico)

## Rotas

---
### Extração de turmas ofertadas

#### Descrição

Rota que faz a extração de dados de um arquivo PDF das turmas ofertadas em determinado período. Esse arquivo é disponibilizado pela coordenação do curso de ciência da computação alguns dias antes do início do período de matrículas. Segue um [exemplo de um arquivo de turmas ofertadas do período 2022.1](https://drive.google.com/file/d/1ERCfq_SOFraGefGGA9yOId_M6zaE_LfC/view?usp=share_link).

As informações extraídas são armazenadas em um **banco de dados** para que estas sejam utilizadas futuramente.

#### URI

```
POST /classes-offered
```

#### Resposta

```
status: 201 Created
```
```json
{
  "name": "(string) Nome do curso cujo o arquivo está se referindo",
  "semester": "(string) Período ao qual arquivo se refere",
  "subjects": [{ 
    "id": "(string) Identificador da disciplina",
    "name": "(string) Nome da disciplina",
    "class_num": "(string) Número da turma cujo informações estão sendo expostas.",
    "credits": "(integer) Quantidade de créditos da cadeira",
    "workload": "(interger) Carga horária da disciplina",
    "schedule": [{
      "day": "(string) Dia da semana da aula em formato de número",
      "init_time": "(string) Horário de inicio da aula",
      "end_time": "(String) Horário de termino da aula" 
    }]
  }]
}
```

---
### Recuperação de turmas ofertadas

#### Descrição

Rota que recupera os dados de turmas ofertadas já armazenados a partir do nome do curso e do semestre que se quer recuperar.

#### URI

```
GET /classes-offered?name=<nome-do-curso>&semestre=<semestre>&required_field=<field1>,<field2>
```

#### Parâmetros da requisição:

- **name**: (Obrigatório) Nome do curso que vai ser recuperado;
- **semester**: (Opcinal) Período específico que se quer recuperar. Caso este não seja passado será retornado as turmas ofertadas mais recenters;
- **required_fields**: (Opcional) Campos que serão retornados. Caso não seja passado, todos os campos existentes serão retornados;

#### Resposta

```
status: 201 Created
```
```json
{
  "_id": "(string) Id do dado no banco de dados",
  "name": "(string) Nome do curso cujo o arquivo está se referindo",
  "semester": "(string) Período ao qual arquivo se refere",
  "subjects": [{ 
    "id": "(string) Identificador da disciplina",
    "name": "(string) Nome da disciplina",
    "class_num": "(string) Número da turma cujo informações estão sendo expostas.",
    "credits": "(integer) Quantidade de créditos da cadeira",
    "workload": "(interger) Carga horária da disciplina",
    "schedule": [{
      "day": "(string) Dia da semana da aula em formato de número",
      "init_time": "(string) Horário de inicio da aula",
      "end_time": "(String) Horário de termino da aula" 
    }]
  }]
}
```

---
### Exclusão de turmas ofertadas

#### Descrição

Rota que deleta os dados de turmas ofertadas já armazenados a partir do nome do curso e do semestre que se quer recuperar.

#### URI

```
DELETE /classes-offered?name=<nome-do-curso>&semestre=<semestre>
```

#### Parâmetros da requisição:

- **name**: (Obrigatório) Nome do curso que vai ser recuperado;
- **semester**: (Obrigatório) Período específico que se quer excluir. Caso este não seja passado será retornado as turmas ofertadas mais recenters;;

#### Resposta

```
status: 204 Deleted successfully
```
```json
{
  "acknowledged": true,
  "deletedCount": 1
}
```
---
### Exclusão de turmas ofertadas

#### Descrição

Rota que deleta os dados de turmas ofertadas já armazenados a partir do nome do curso e do semestre que se quer recuperar.

#### URI

```
DELETE /classes-offered?name=<nome-do-curso>&semestre=<semestre>
```

#### Parâmetros da requisição:

- **name**: (Obrigatório) Nome do curso que vai ser recuperado;
- **semester**: (Obrigatório) Período específico que se quer excluir. Caso este não seja passado será retornado as turmas ofertadas mais recenters;;

#### Resposta

```
status: 204 Deleted successfully
```
```json
{
  "acknowledged": true,
  "deletedCount": 1
}
```
---





