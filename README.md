<div align="center">

# 🚁 Bluewater

**API REST para gestão de uma frota de drones: operadores, missões georreferenciadas, manutenção e reparos.**

![PHP](https://img.shields.io/badge/PHP-8.0-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-8-FF2D20?logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?logo=openapiinitiative&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

---

## 📖 A história

O Bluewater nasceu como **desafio técnico do processo seletivo da Fundação SDTP**. O enunciado: construir o back-end que uma organização usaria para coordenar uma frota de drones. Quem pilota cada aeronave, quais drones participam de cada missão, onde e quando ela acontece, e qual o histórico de manutenção de cada equipamento.

Tive **4 dias** (26 a 29 de outubro de 2021) para sair de um repositório vazio e entregar uma API que outra pessoa conseguisse **subir com um comando, explorar pelo navegador e validar com testes automatizados**. Por isso, além das regras de negócio, gastei parte do tempo em três coisas que considero inegociáveis num projeto de equipe:

1. **Ambiente reproduzível:** Docker Compose com Nginx, PHP-FPM e PostgreSQL, sem precisar instalar PHP ou Composer na máquina.
2. **Contrato documentado:** especificação OpenAPI 3 servida por uma Swagger UI dentro da própria aplicação.
3. **Rede de segurança:** testes de feature cobrindo o CRUD de todas as entidades.

O histórico de commits conta essa evolução passo a passo: estrutura inicial → um domínio por vez (Operator, Drone, Mission, Repair, Task) → relacionamento N:N entre drones e missões → testes → documentação da API.

---

## ✨ Destaques técnicos

| | |
|---|---|
| 🧱 **Modelagem relacional** | 5 entidades com relacionamentos 1:N e N:N (tabela pivô `drone_mission`), chaves estrangeiras e restrições de unicidade (CPF, serial, codinome da missão). |
| 🆔 **UUID como chave primária** | IDs gerados no evento `creating` do Eloquent com `ramsey/uuid`, evitando IDs sequenciais previsíveis expostos na API. |
| 🗑️ **Soft deletes** | Registros removidos continuam no banco (`deleted_at`), preservando o histórico operacional de drones, missões e manutenções. |
| 🎛️ **API Resources** | Camada de serialização (`app/Http/Resources`) que separa o formato da resposta JSON do modelo de dados. |
| 🧪 **Testes automatizados** | 26 testes de feature com PHPUnit + Faker cobrindo criação, listagem, consulta, atualização e remoção de cada recurso, além do vínculo drone ↔ missão. |
| 🌱 **Factories & Seeders** | Banco populado com dados realistas em um comando, útil para demonstração e para os testes. |
| 📘 **Swagger / OpenAPI 3** | Documentação interativa disponível em `/api/docs`, com schemas e exemplos de payload. |
| 🐳 **Infra containerizada** | Três serviços orquestrados (app, servidor web e banco) com rede isolada, volume persistente e *healthcheck* no PostgreSQL. |
| 🔄 **Manutenção contínua** | Dependabot ativo, mantendo dependências como `laravel/framework` e `guzzlehttp/guzzle` atualizadas com patches de segurança. |

---

## 🗺️ Modelo de domínio

```mermaid
erDiagram
    OPERATOR ||--o{ DRONE : "pilota"
    DRONE ||--o{ REPAIR : "recebe"
    DRONE ||--o{ TASK : "possui"
    DRONE ||--o{ DRONE_MISSION : "participa"
    MISSION ||--o{ DRONE_MISSION : "envolve"

    OPERATOR {
        uuid id PK
        string cpf UK
        string name
    }
    DRONE {
        uuid id PK
        string codename
        string manufacturer
        string model
        string serial UK
        uuid operator_id FK
    }
    MISSION {
        uuid id PK
        string codename UK
        float latitude
        float longitude
        float radius
        date date
    }
    DRONE_MISSION {
        uuid id PK
        uuid drone_id FK
        uuid mission_id FK
    }
    REPAIR {
        uuid id PK
        string description
        date date
        uuid drone_id FK
    }
    TASK {
        uuid id PK
        string title
        string description
        date date
        boolean is_completed
        uuid drone_id FK
    }
```

- **Operator:** pessoa responsável por pilotar drones, identificada pelo CPF.
- **Drone:** aeronave da frota, com fabricante, modelo e número de série único.
- **Mission:** operação em campo com coordenadas (latitude/longitude), raio de atuação e data.
- **Repair:** histórico de reparos realizados em um drone.
- **Task:** tarefas de manutenção/checklist de um drone, com status de conclusão.

---

## 🏗️ Arquitetura

```mermaid
flowchart LR
    Client([Cliente HTTP / Swagger UI]) -->|:8080| Nginx[Nginx<br/>bluewater-server]
    Nginx -->|FastCGI :9000| App[PHP 8.0 FPM + Laravel 8<br/>bluewater-app]
    App -->|PDO pgsql :5432| DB[(PostgreSQL<br/>bluewater-database)]
```

Dentro da aplicação, cada requisição percorre um fluxo enxuto:

```
routes/api.php  →  Controllers/Api  →  Models (Eloquent)  →  Resources (JSON)
```

<details>
<summary><b>📂 Estrutura de pastas relevante</b></summary>

```
app/
├── Http/
│   ├── Controllers/Api/   # Um controller por recurso + DroneMissionController (vínculo N:N)
│   └── Resources/         # Serialização JSON de cada entidade
└── Models/                # Operator, Drone, Mission, Repair, Task, DroneMission (pivot)
database/
├── migrations/            # Schema com UUIDs, FKs e soft deletes
├── factories/             # Geração de dados fake com Faker
└── seeders/               # População inicial do banco
public/swagger/swagger.yaml  # Especificação OpenAPI 3
tests/Feature/             # Testes de CRUD por recurso
docker-compose.yml         # app + nginx + postgres
```

</details>

---

## 🔌 Endpoints

Base URL: `http://localhost:8080/api` · Documentação interativa: **http://localhost:8080/api/docs**

| Recurso | Método | Rota | Descrição |
|---|---|---|---|
| **Operators** | `GET` `POST` | `/operators` | Lista / cria operadores |
| | `GET` `PUT` `DELETE` | `/operators/{id}` | Consulta / atualiza / remove |
| **Drones** | `GET` `POST` | `/drones` | Lista / cria drones |
| | `GET` `PUT` `DELETE` | `/drones/{id}` | Consulta / atualiza / remove |
| | `GET` | `/drones/{id}/missions` | Missões das quais o drone participa |
| | `GET` | `/drones/{id}/repairs` | Histórico de reparos do drone |
| | `GET` | `/drones/{id}/tasks` | Tarefas de manutenção do drone |
| **Missions** | `GET` `POST` | `/missions` | Lista / cria missões |
| | `GET` `PUT` `DELETE` | `/missions/{id}` | Consulta / atualiza / remove |
| | `GET` | `/missions/{id}/drones` | Drones alocados na missão |
| **Repairs** | `GET` `POST` | `/repairs` | Lista / registra reparos |
| | `GET` `PUT` `DELETE` | `/repairs/{id}` | Consulta / atualiza / remove |
| **Tasks** | `GET` `POST` | `/tasks` | Lista / cria tarefas |
| | `GET` `PUT` `DELETE` | `/tasks/{id}` | Consulta / atualiza / remove |
| **Attach** | `POST` | `/attach` | Vincula um drone a uma missão |

<details>
<summary><b>💡 Exemplo: cadastrar um drone e alocá-lo em uma missão</b></summary>

```bash
# 1. Criar um drone
curl -X POST http://localhost:8080/api/drones \
  -H "Content-Type: application/json" \
  -d '{
        "codename": "Blue Falcon",
        "manufacturer": "DJI",
        "model": "Matrice 300",
        "serial": "12345678",
        "operator_id": "<uuid-do-operador>"
      }'

# 2. Vincular o drone a uma missão
curl -X POST http://localhost:8080/api/attach \
  -H "Content-Type: application/json" \
  -d '{ "drone_id": "<uuid-do-drone>", "mission_id": "<uuid-da-missao>" }'

# 3. Consultar os drones da missão
curl http://localhost:8080/api/missions/<uuid-da-missao>/drones
```

</details>

---

## 🚀 Como executar

**Pré-requisitos:** [Docker](https://docs.docker.com/get-docker/) e [Docker Compose](https://docs.docker.com/compose/install/). Não é preciso ter PHP nem Composer instalados.

**1. Clonar e instalar as dependências** (usando a imagem oficial do Composer):

```bash
git clone https://github.com/ikkidominico/sdtp-bluewater-php-laravel.git
cd sdtp-bluewater-php-laravel
docker run --rm -v $(pwd):/app composer install
sudo chown -R $USER:$USER .
```

**2. Configurar o ambiente:**

```bash
cp .env.example .env
```

No `.env`, aponte a conexão para o container do PostgreSQL:

```env
DB_CONNECTION=pgsql
DB_HOST=database
DB_PORT=5432
DB_DATABASE=bluewater
DB_USERNAME=bluewater
DB_PASSWORD=bluewater
```

**3. Subir os containers e preparar a aplicação:**

```bash
docker-compose up -d
docker-compose exec app php artisan key:generate
docker-compose exec app php artisan config:cache
```

**4. Criar o schema e popular o banco com dados de exemplo:**

```bash
docker-compose exec app php artisan migrate --seed
```

Pronto! A API está em **http://localhost:8080/api** e o Swagger em **http://localhost:8080/api/docs**.

<details>
<summary><b>🔎 Conferir a conexão com o banco via Tinker</b></summary>

```bash
docker-compose exec app php artisan tinker
```

```php
>>> \DB::table('migrations')->get();
```

</details>

---

## 🧪 Testes

Os testes de feature exercitam as rotas reais da API. Como alguns deles reaproveitam operadores, drones e missões existentes, **rode o seed antes** (passo 4 acima) e então:

```bash
docker-compose exec app php artisan test
```

| Suíte | Cenários |
|---|---|
| `OperatorTest` | criar, listar, consultar, atualizar, remover |
| `DroneTest` | criar, listar, consultar, atualizar, remover |
| `MissionTest` | criar, listar, consultar, atualizar, remover |
| `RepairTest` | criar, listar, consultar, atualizar, remover |
| `TaskTest` | criar, listar, consultar, atualizar, remover |
| `DroneMissionTest` | vincular drone ↔ missão |

---

## 🧭 Aprendizados e próximos passos

Olhando para este projeto hoje, com mais experiência, estes são os pontos que eu evoluiria numa versão de produção, e que mostram como enxergo a maturidade de uma API:

- **Validação de entrada** com Form Requests, retornando `422` com mensagens claras em vez de depender das restrições do banco.
- **Autenticação** com Laravel Sanctum (já presente nas dependências) para proteger as rotas.
- **Isolamento dos testes** com `RefreshDatabase` e um banco dedicado (SQLite em memória), tornando a suíte independente do seed.
- **Paginação e filtros** nas listagens (ex.: missões por data ou por região).
- **Consistência das respostas**, padronizando os endpoints de relacionamento via API Resources e ajustando a relação `Drone → Operator` para `belongsTo`.
- **Pipeline de CI** (GitHub Actions) rodando testes e análise estática a cada pull request.
- **Atualização de stack** para PHP 8.3 e Laravel 11.

---

## 👤 Autor

**Luiz Dominico**

[![GitHub](https://img.shields.io/badge/GitHub-ikkidominico-181717?logo=github)](https://github.com/ikkidominico)

---

<div align="center">

Distribuído sob a licença MIT. Veja [LICENSE](LICENSE) para mais detalhes.

</div>
