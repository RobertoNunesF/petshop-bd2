# Petshop — Atividade Final de Banco de Dados II

Aplicação de terminal para um petshop: cadastro de tutores e pets, catálogo de serviços, agendamentos, pagamentos e prontuário de atendimentos.

> O enunciado do trabalho está em [ENUNCIADO.md](ENUNCIADO.md).

## Integrantes

- _Derek Formentin de Oliveira_
- _Hope Borba Lemes_
- _Luiz Teodoro Sartori de Freitas_
- _Roberto Nunes Ferreira_

## TODO (até a entrega na Aula 18)

> Seção de organização do grupo: apagar antes de entregar. Antes de começar, rode `git pull`; ao terminar cada item, marque o `[x]` aqui no mesmo commit. Cada tarefa mexe em arquivos diferentes, para não dar conflito.

### Tarefa 1: Banco e modelo ER (responsável: Luiz Freitas)

- [ ] **Imagem do modelo ER** gerada pelo DBeaver a partir do banco real, salva em `docs/modelo_er.png`:
  1. Suba os bancos: `docker compose up -d`.
  2. No DBeaver: **Nova conexão → PostgreSQL**, com host `localhost`, porta `5433`, banco `petshop`, usuário `petshop` e senha `petshop`. Na primeira vez, ele pede para baixar o driver.
  3. Abra `petshop → Bancos de dados → petshop → Schemas → public`, dê dois cliques e vá na aba **Diagrama ER** (*ER Diagram*).
  4. Organize as tabelas (botão direito → **Layout**) e exporte: botão direito no diagrama → **Exportar diagrama** (*Export diagram*) → PNG.
  5. No README, logo abaixo de "Modelo ER:", coloque `![Modelo ER](docs/modelo_er.png)`.

  Conferir na imagem: as 5 tabelas com as PKs, as 4 FKs (`pets.tutor_id`, `agendamentos.pet_id`, `agendamentos.servico_id` e `pagamentos.agendamento_id`) e a relação 1:1 entre agendamento e pagamento.
- [ ] **Mais dados de exemplo:** 2 tutores, 3 pets e alguns agendamentos, pagamentos e atendimentos a mais, com os `pet_id` batendo entre `database/postgres.sql` e `database/mongo.js`. Para testar, recrie os bancos: `docker compose down -v && docker compose up -d`.

Arquivos: `docs/`, `database/postgres.sql`, `database/mongo.js` e a linha da imagem no README.

### Tarefa 2: Relatórios novos (responsável: Derek Formentin de Oliveira)

- [x] **Relatório com `GROUP BY` no PostgreSQL:** faturamento por serviço (quantidade de pagamentos e total pago por serviço) como opção 8 do menu de Pagamentos. Função nova em `pagamento_repository.py`, opção nova em `pagamento_menu.py`.
- [x] **Relatório com `aggregate` no MongoDB:** quantidade de atendimentos por tipo (`$group`) como opção nova do menu de Atendimentos. Função nova em `atendimento_repository.py`, opção nova em `atendimento_menu.py`.
- [x] **Regra nova no `$jsonSchema`** (ex.: `maxItems` na lista de vacinas) em `database/mongo.js`, testada com a opção 7 do menu de Atendimentos. Avisar a Tarefa 1, que também mexe nesse arquivo.

Arquivos: `app/repositories/`, `app/menus/` e o trecho do `$jsonSchema` no `database/mongo.js`.

### Tarefa 3: Guia de avaliação no README (responsável: Hope Borba)

Não haverá apresentação: o professor vai entender o trabalho só pelo README.

- [x] **Seção "Onde encontrar cada item do enunciado"**, logo depois de "Como executar": uma tabela ligando cada exigência (3 tabelas com PK/FK, CRUD, `JOIN`, `$jsonSchema`, campos obrigatórios, tipos, `enum`/`minimum`/`maximum`, `pattern`, índice e integração) ao arquivo/função e à opção do menu onde ela aparece.
- [x] **Passo a passo curto para testar tudo pelo menu** (ex.: Atendimentos → 7 para o documento inválido, → 9 para o índice, menu principal → 7 para a integração), com um exemplo da saída esperada.
- [x] **Ajustes de texto:** trocar "para a apresentação" por "para testar" (seção "Acessar os bancos direto" e menu de Atendimentos) e incluir `tzdata` na lista de bibliotecas (fuso horário no Windows).
- [ ] **Por último**, depois que as Tarefas 1 e 2 terminarem: incluir os relatórios novos no guia e apagar esta seção de TODO.

Arquivos: só o `README.md`.

## Tecnologias

| Item | Escolha |
|---|---|
| Linguagem | Python 3.10+ |
| Banco relacional | PostgreSQL 17 |
| Banco não relacional | MongoDB 8 |
| Ambiente dos bancos | Docker Compose |

## Como executar

**Pré-requisitos:** [Python](https://www.python.org/downloads/) 3.10+ e [Docker](https://docs.docker.com/get-docker/).

```bash
cd bd2
python -m venv .venv                 # cria o ambiente virtual (só na primeira vez)
source .venv/bin/activate            # Linux/macOS  |  Windows: .venv\Scripts\activate
pip install -r requirements.txt      # instala as dependências
cp .env.example .env                 # cria o arquivo de configuração
docker compose up -d                 # sobe o PostgreSQL e o MongoDB
python main.py                       # abre o menu da aplicação
```

Bibliotecas usadas (em `requirements.txt`): `psycopg` (PostgreSQL), `pymongo` (MongoDB), `python-dotenv` (lê o `.env`), `tabulate` (mostra tabelas no terminal) e `tzdata` (fuso horário no Windows).

Na primeira vez que os bancos sobem, os scripts da pasta `database/` rodam sozinhos e criam as tabelas, a coleção, a validação, o índice e os dados de exemplo. Não é preciso instalar `psql` nem `mongosh`.

| Comando | O que faz |
|---|---|
| `docker compose up -d` | Sobe os dois bancos |
| `docker compose down` | Desliga os bancos (os dados continuam salvos) |
| `docker compose down -v && docker compose up -d` | **Apaga tudo** e recria os bancos do zero com os scripts |

> Alterou o `postgres.sql` ou o `mongo.js`? Recrie os bancos com o último comando acima: os scripts só rodam quando o banco está vazio.

### Rodar os scripts manualmente

Os dois scripts apagam e recriam tudo o que criam, então podem ser rodados de novo quantas vezes for preciso.

**No Docker** (sem apagar os containers):

```bash
docker exec -i petshop-postgres psql -U petshop -d petshop < database/postgres.sql
docker exec petshop-mongo mongosh --quiet petshop /docker-entrypoint-initdb.d/mongo.js
```

**Sem Docker** (PostgreSQL e MongoDB instalados na máquina):

```bash
createdb petshop                              # só na primeira vez
psql -d petshop -f database/postgres.sql
mongosh petshop database/mongo.js
```

Se o seu PostgreSQL pedir usuário e senha, use `psql -U seu_usuario -d petshop -f database/postgres.sql`.

Depois ajuste o `.env` para as portas padrão e o seu usuário do PostgreSQL:

```env
PG_HOST=localhost
PG_PORT=5432
PG_USER=seu_usuario
PG_PASSWORD=sua_senha
MONGO_URL=mongodb://localhost:27017
```

> No Linux, se você entra no `psql` sem senha, use `PG_HOST=/run/postgresql` e deixe `PG_PASSWORD` vazio.

### Acessar os bancos direto (para testar)

```bash
docker exec -it petshop-postgres psql -U petshop -d petshop
docker exec -it petshop-mongo mongosh petshop
```

As portas no computador são **5433** (PostgreSQL) e **27018** (MongoDB), para não conflitar com bancos já instalados na máquina.

## Onde encontrar cada item do enunciado

Tabela para localizar cada exigência do [ENUNCIADO.md](ENUNCIADO.md) no código e no menu da aplicação (`python main.py`). Na coluna "No menu", o número entre parênteses é a opção que se digita (primeiro no menu principal, depois no submenu).

| Exigência do enunciado | Onde está (arquivo / função) | No menu |
|---|---|---|
| Pelo menos 3 tabelas relacionadas | [database/postgres.sql](database/postgres.sql): 5 tabelas (`tutores`, `pets`, `servicos`, `agendamentos`, `pagamentos`). O modelo ER está na seção "Banco relacional (PostgreSQL)" | Tutores (1), Pets (2), Serviços (3), Agendamentos (4) e Pagamentos (5): uma opção por tabela |
| Chaves primárias e estrangeiras | `postgres.sql`: `id SERIAL PRIMARY KEY` em todas as tabelas; FKs em `pets.tutor_id`, `agendamentos.pet_id`, `agendamentos.servico_id` e `pagamentos.agendamento_id` (esta também é `UNIQUE`) | Tutores (1) → Excluir (5) no tutor 1, que tem pets: o banco recusa por causa da FK |
| Inclusão, consulta, alteração e exclusão (PostgreSQL) | [app/repositories/](app/repositories/): `criar`, `listar`, `buscar_por_id`, `atualizar` e `excluir` em `tutor_repository.py`, `pet_repository.py`, `servico_repository.py`, `agendamento_repository.py` e `pagamento_repository.py` | Em cada um dos menus 1 a 5: Listar (1), Buscar (2), Incluir (3), Alterar (4) e Excluir (5) |
| Consulta com `JOIN` | `agenda_do_dia()` em [agendamento_repository.py](app/repositories/agendamento_repository.py) (4 tabelas); `do_mes()` em [pagamento_repository.py](app/repositories/pagamento_repository.py) (5 tabelas); `pendentes()` no mesmo arquivo (`LEFT JOIN`); e a consulta no final do `postgres.sql` | Agendamentos (4) → Agenda do dia (6); Pagamentos (5) → Pagamentos do mês (7); Pagamentos (5) → Concluídos sem pagamento (6) |
| Inclusão, consulta, alteração e exclusão (MongoDB) | [atendimento_repository.py](app/repositories/atendimento_repository.py): `criar`, `listar`, `listar_por_pet`, `buscar_por_id`, `atualizar` e `excluir` | Atendimentos (6) → Listar (1), Histórico de um pet (2), Buscar por _id (3), Incluir (4), Alterar (5) e Excluir (6) |
| Validação com `$jsonSchema` | [database/mongo.js](database/mongo.js): `db.createCollection("atendimentos", { validator: { $jsonSchema: ... } })` | Atendimentos (6) → Ver regras de validação (8) e Testar documento inválido (7) |
| Campos obrigatórios (`required`) | `mongo.js`: `required: ["pet_id", "data", "tipo"]` e, dentro de cada vacina, `["nome", "lote"]` | Atendimentos (6) → Testar documento inválido (7): o documento de teste não tem `data` nem o `lote` da vacina |
| Validação de tipos (`bsonType`) | `mongo.js`: `pet_id` inteiro, `data` data, `peso_kg` número, `microchip` texto, `vacinas` lista e `observacoes` texto | Atendimentos (6) → Testar documento inválido (7): o `pet_id` vai como texto |
| Regras `enum`, `minimum`, `maximum`, `minLength` e `maxLength` | `mongo.js`: `tipo` com `enum` (banho, tosa, consulta, vacina); `peso_kg` entre 0.1 e 150; `pet_id` com mínimo 1; `observacoes` com `maxLength` 500; nome da vacina com `minLength` 2 | Atendimentos (6) → Testar documento inválido (7): `tipo` "hospedagem" e peso 200 |
| `pattern` (expressão regular) | `mongo.js`: `microchip` com `^[0-9]{15}$` (exatamente 15 dígitos) | Atendimentos (6) → Testar documento inválido (7): microchip `ABC123` |
| Índice no MongoDB | `mongo.js`: `createIndex({ pet_id: 1 }, { name: "idx_pet_id" })`; `indices()` e `plano_da_busca_por_pet()` em `atendimento_repository.py`. O motivo do índice está na seção "Banco não relacional (MongoDB)" | Atendimentos (6) → Ver índice e plano da busca (9); o Histórico de um pet (2) também usa o índice |
| Funcionalidade que usa os dois bancos | [app/services/ficha_pet_service.py](app/services/ficha_pet_service.py): `ficha_completa()`, mostrada por [ficha_menu.py](app/menus/ficha_menu.py) | Ficha completa do pet (7), no menu principal |

## Passo a passo para testar tudo pelo menu

Com os bancos no ar (`docker compose up -d`), rode `python main.py`. Os exemplos abaixo usam os dados de exemplo recém-criados. Datas e horas mudam conforme o dia em que os bancos foram criados (os scripts usam a data de hoje), e a ordem de algumas linhas pode variar. Para voltar de um submenu, digite `0`.

**1. Conexões.** Ao abrir, a aplicação testa os dois bancos:

```text
PostgreSQL OK: PostgreSQL 17.x ...
MongoDB OK: versão 8.x.x
```

**2. Consultas com `JOIN` (PostgreSQL).**

- **Agendamentos (4) → Agenda do dia (6)**, com Enter para usar a data de hoje: mostra, em ordem de horário, o pet, o tutor, o serviço, a duração e o preço de cada agendamento do dia. Os dados vêm de 4 tabelas.
- **Pagamentos (5) → Pagamentos do mês (7)**: lista os pagamentos do mês com tutor, pet e serviço (5 tabelas) e termina com o total:

```text
Total recebido no mês: R$ 440.00 (4 pagamentos)
```

**3. Regras do banco relacional.** Cada uma é recusada pelo PostgreSQL, e a aplicação traduz o erro:

- **Pagamentos (5) → Incluir (3)**, com o agendamento `1` (já pago), Enter no valor e forma `pix`:

```text
Erro: Este agendamento já tem pagamento (cada agendamento só pode ser pago uma vez).
```

- **Tutores (1) → Excluir (5)**, com o id `1` e confirmando com `s` (a tutora Ana tem pets):

```text
Erro: Não é possível excluir: existem registros ligados a ele em "pets".
```

**4. CRUD no PostgreSQL.** Em Tutores (1), Pets (2), Serviços (3), Agendamentos (4) e Pagamentos (5), as opções 1 a 5 fazem Listar, Buscar, Incluir, Alterar e Excluir. Em Tutores (1) → Listar (1) aparecem os 3 tutores de exemplo.

**5. CRUD no MongoDB.** Em Atendimentos (6), as opções 1 a 6 fazem Listar, Histórico de um pet, Buscar por `_id`, Incluir, Alterar e Excluir. Em Listar (1) aparecem os 7 atendimentos de exemplo, com o nome do pet vindo do PostgreSQL.

**6. Documento inválido: Atendimentos (6) → Testar documento inválido (7).** A aplicação mostra o documento que vai tentar inserir e o MongoDB o recusa, listando cada regra do `$jsonSchema` que foi quebrada:

```text
Documento recusado pela validação do MongoDB ($jsonSchema):
  - data: campo obrigatório não informado (required)
  - pet_id: tipo errado: esperado int, recebido string (bsonType)
  - tipo: "hospedagem" não é um valor permitido (enum: banho, tosa, consulta, vacina)
  - peso_kg: 200 é maior que o máximo 150 (maximum)
  - microchip: "ABC123" não bate com a expressão regular ^[0-9]{15}$ (pattern)
  - vacinas[0].lote: campo obrigatório não informado (required)
```

**7. Regras gravadas: Atendimentos (6) → Ver regras de validação (8).** Mostra o `$jsonSchema` da coleção em JSON (`required`, `enum`, `minimum`, `maximum`, `pattern` e os tipos).

**8. Índice: Atendimentos (6) → Ver índice e plano da busca (9).** Mostra os índices da coleção (`_id_` e `idx_pet_id`) e pede o id de um pet. Com o id `1`, a comparação da busca fica assim:

| busca | plano | índice usado | documentos lidos | chaves do índice lidas | documentos devolvidos |
|---|---|---|---|---|---|
| com índice | FETCH <- IXSCAN | idx_pet_id | 3 | 3 | 3 |
| sem índice (forçada) | COLLSCAN | nenhum | 7 | 0 | 3 |

Com o índice, o MongoDB lê só os 3 documentos do pet. Sem ele, lê os 7 da coleção e descarta os que não são do pet. Quanto maior a coleção, maior a diferença.

**9. Integração: menu principal → Ficha completa do pet (7).** Digite o id `1` (Thor). A ficha junta os dois bancos:

```text
========== FICHA DE THOR ==========

[PostgreSQL] Pet e tutor
  Pet:     Thor (cachorro, Golden Retriever), 6 anos
  Tutor:   Ana Souza  |  (51) 99999-1111  |  ana.souza@email.com

[MongoDB] Resumo clínico
  Peso atual:    32.0 kg (em DD/MM/AAAA 09:00)
  Microchip:     985112003456789
  Última vacina: V10, Antirrábica (em DD/MM/AAAA 10:00)

[PostgreSQL] Agendamentos e pagamentos
  (tabela com os agendamentos do Thor e o valor pago de cada um)
  Total pago: R$ 210.00
  Próximo agendamento: nenhum

[MongoDB] Histórico de atendimentos (3)
  (tabela com a vacina, o banho e a consulta)

[PostgreSQL x MongoDB] Conferência
  Todo agendamento concluído tem a sua ficha de atendimento.
```

As seções marcadas com `[PostgreSQL]` (pet, tutor, agendamentos e total pago) e com `[MongoDB]` (peso, microchip, vacina e histórico) vêm de bancos diferentes. A "Conferência" cruza os dois.

## Estrutura do projeto

```text
bd2/
├── database/
│   ├── postgres.sql      # tabelas, chaves, CHECKs, dados de exemplo e JOIN
│   └── mongo.js          # coleção, validação $jsonSchema, índice e exemplos (roda no mongosh)
├── app/
│   ├── config/           # conexões com PostgreSQL e MongoDB
│   ├── menus/            # submenus do terminal (um por tabela/coleção)
│   ├── repositories/     # consultas de cada tabela/coleção (CRUD)
│   ├── utils/            # leitura do teclado, tabelas e tradução de erros
│   └── services/
│       └── ficha_pet_service.py   # integração entre os dois bancos
├── main.py               # menu principal (ponto de entrada)
├── requirements.txt      # dependências Python
├── docker-compose.yml
└── .env.example
```

## Banco relacional (PostgreSQL)

Modelo ER:

```mermaid
erDiagram
    tutores ||--o{ pets : "tem"
    pets ||--o{ agendamentos : "tem"
    servicos ||--o{ agendamentos : "aparece em"
    agendamentos ||--o| pagamentos : "tem"

    tutores {
        serial id PK
        varchar nome
        char cpf UK
        varchar email UK
        varchar telefone
    }
    pets {
        serial id PK
        int tutor_id FK
        varchar nome
        varchar especie
        varchar raca
        int idade_informada
        date idade_informada_em
    }
    servicos {
        serial id PK
        varchar procedimento UK
        int duracao_min
        numeric valor
    }
    agendamentos {
        serial id PK
        int pet_id FK
        int servico_id FK
        timestamp data_hora
        varchar status
    }
    pagamentos {
        serial id PK
        int agendamento_id FK,UK
        numeric valor
        varchar forma_pagamento
        timestamp data_pagamento
    }
```

Decisões do modelo:

- **A chave estrangeira fica no lado "muitos"**: um tutor tem vários pets, então `tutor_id` fica em `pets`.
- **`servicos` é um catálogo** (banho, tosa, consulta). Quem liga pet e serviço é o agendamento.
- **Cada agendamento tem no máximo um pagamento**, por isso `agendamento_id` é `UNIQUE` em `pagamentos`.
- **Idade do pet**: muitos tutores não sabem a data de nascimento, então guardamos a idade que o tutor informou (`idade_informada`) e a data em que ela foi informada (`idade_informada_em`). A idade atual é calculada na consulta, somando os anos que passaram desde então: um pet cadastrado com 3 anos aparece com 4 um ano depois, sem ninguém atualizar nada.
- **Dinheiro usa `NUMERIC(10,2)`**, nunca `FLOAT`, para não ter erro de arredondamento.
- **`CHECK`** limita `status` a agendado/concluido/cancelado, `forma_pagamento` a dinheiro/pix/cartao, o CPF a 11 dígitos e a idade a 0–40 anos.

Consultas com JOIN:

- **Agenda do dia** (menu Agendamentos → opção 6): junta `agendamentos`, `pets`, `tutores` e `servicos` para mostrar, em ordem de horário, o pet, o tutor com telefone, o serviço, a duração e o preço. Está em `agenda_do_dia()` no [agendamento_repository.py](app/repositories/agendamento_repository.py).
- **Pagamentos do mês** (menu Pagamentos → opção 7): junta as 5 tabelas para listar os pagamentos do mês atual com tutor, pet e serviço, e mostra o total recebido. Está em `do_mes()` no [pagamento_repository.py](app/repositories/pagamento_repository.py) e também no final do [postgres.sql](database/postgres.sql).
- **Concluídos sem pagamento** (menu Pagamentos → opção 6): `LEFT JOIN` entre `agendamentos` e `pagamentos` com `WHERE pg.id IS NULL`, para achar os atendimentos feitos que ainda não foram pagos. Está em `pendentes()` no mesmo arquivo.

Regras dos pagamentos:

- **Só agendamentos concluídos podem ser pagos.** Essa regra fica na aplicação, porque depende do status de outra tabela.
- **Cada agendamento só pode ser pago uma vez.** Quem garante é o banco, com o `UNIQUE` em `agendamento_id`. A aplicação não confere antes, de propósito, para mostrar o banco recusando.
- **O valor sugerido é o preço do serviço**, mas pode ser alterado (um desconto, por exemplo). Ele fica gravado no pagamento: se o preço do serviço mudar depois, o que foi pago não muda.

## Banco não relacional (MongoDB)

Coleção **`atendimentos`**: a ficha (prontuário) de cada atendimento do pet.

| Campo | Regra |
|---|---|
| `pet_id` | obrigatório; é o `id` do pet no PostgreSQL |
| `data` | obrigatório; data do atendimento |
| `tipo` | obrigatório; `enum`: banho, tosa, consulta ou vacina |
| `peso_kg` | número entre 0.1 e 150 (`minimum` / `maximum`) |
| `microchip` | `pattern` (regex): exatamente 15 dígitos |
| `vacinas` | lista de `{ nome, lote }` |
| `observacoes` | texto com `maxLength` |

**Índice em `pet_id`**: a busca mais comum é "o histórico deste pet", e é por esse campo que a aplicação liga o MongoDB ao PostgreSQL. Sem o índice, o MongoDB teria que ler a coleção inteira a cada consulta.

**Quem valida é o MongoDB, não a aplicação.** O app monta o documento com o que foi digitado e manda para o banco. Se algo quebrar o `$jsonSchema`, o MongoDB recusa (erro 121), e o app lista cada regra quebrada em português. Um peso digitado como texto, por exemplo, é enviado como texto, de propósito, para o `bsonType` recusar.

**O MongoDB não tem chave estrangeira.** Por isso, antes de inserir, a aplicação confere no PostgreSQL se o `pet_id` existe.

O menu **Atendimentos (MongoDB)** tem, além do CRUD, três opções feitas para testar:

| Opção | O que mostra |
|---|---|
| 7 - Testar documento inválido | Tenta inserir um documento que quebra 6 regras: `pet_id` como texto (`bsonType`), `tipo` fora do `enum`, peso acima do `maximum`, microchip fora do `pattern`, vacina sem `lote` e `data` ausente (`required`) |
| 8 - Ver regras de validação | O `$jsonSchema` que está gravado na coleção |
| 9 - Ver índice e plano da busca | Os índices da coleção e o `explain` da busca por `pet_id`, com o índice (`IXSCAN`, lê só os documentos do pet) e sem ele (`COLLSCAN`, lê a coleção inteira) |

## Integração entre os bancos

A opção **Ficha completa do pet** junta os dois bancos usando o `pet_id`:

```text
PostgreSQL                          MongoDB
pet, tutor, agendamentos,     +     histórico de atendimentos,
total pago                          última vacina, peso atual
                 \                 /
                  ficha completa do pet
```

A lógica está em [ficha_pet_service.py](app/services/ficha_pet_service.py), em quatro passos:

1. **PostgreSQL:** busca o pet e o tutor.
2. **PostgreSQL:** busca os agendamentos do pet com o pagamento de cada um (`LEFT JOIN`). Daí saem o total pago e o próximo agendamento.
3. **MongoDB:** busca o histórico de atendimentos do pet, usando o índice em `pet_id`. Daí saem o peso atual, o microchip e a última vacina.
4. **Cruzamento:** procura agendamentos concluídos no PostgreSQL que não têm ficha no MongoDB do mesmo dia e do mesmo tipo, ou seja, atendimentos feitos que ninguém registrou no prontuário.

Nenhum dos dois bancos consegue montar essa ficha sozinho: o PostgreSQL não tem o prontuário, e o MongoDB não sabe quem é o tutor nem quanto foi pago.

## Por que cada dado está em cada banco

**No PostgreSQL** ficam os dados com estrutura fixa e muitas ligações entre si: tutores, pets, serviços, agendamentos e pagamentos. Esses dados precisam de chaves estrangeiras (um agendamento não pode apontar para um pet que não existe), de regras rígidas (`CHECK`, `UNIQUE`) e de consultas que cruzam várias tabelas com `JOIN`. Isso vale principalmente para o dinheiro.

**No MongoDB** ficam os atendimentos, porque cada ficha tem um formato diferente: uma consulta registra peso e observações, uma vacina registra uma lista de vacinas com lote, um banho quase não tem informação extra. Em uma tabela isso viraria muitas colunas vazias ou tabelas extras. No MongoDB cada documento guarda só o que aquele atendimento tem, e o `$jsonSchema` ainda garante os campos obrigatórios e os formatos.
