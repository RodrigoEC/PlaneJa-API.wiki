## Sumário


## Rotas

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
  "subjects": [{ /* Lista de disciplinas disponíveis no período. */

    "id": "(string) Identificador da disciplina",
    "name": "(string) Nome da disciplina",
    "class_num": "(string) Número da turma cujo informações estão sendo expostas.",
    "credits": "(integer) Quantidade de créditos da cadeira",
    "workload": "(interger) Carga horária da disciplina",
    "schedule": [{ // Horários de aula daquela disciplina, como dia da semana, horários e inicio e fim das aulas.
      "day": "(string) Dia da semana em formato de número",
      "init_time": "(string) Horário de inicio da aula",
      "end_time": "(String) Horário de termino da aula" 
    }]
  }]
```









