# AlgaSensors

Sistema de gerenciamento e monitoramento de sensores de temperatura baseado em arquitetura de microsserviços com **Java 21**, **Spring Boot 3**, **RabbitMQ** e **H2 Database**.

## Visão Geral da Arquitetura

O projeto é composto por três microsserviços independentes que se comunicam de forma síncrona (REST) e assíncrona (mensageria via RabbitMQ):

```mermaid
flowchart LR
    Client["Cliente / Sensor"]
    DM["device-management<br/>(:8080)"]
    TP["temperature-processing<br/>(:8081)"]
    TM["temperature-monitoring<br/>(:8082)"]
    RMQ["RabbitMQ<br/>(:5672 / :15672)"]

    Client -->|"REST /api/sensors"| DM
    DM -->|"REST (RestClient)"| TM
    Client -->|"POST text/plain"| TP
    TP -->|"Publica (Fanout Exchange)"| RMQ
    RMQ -->|"Consome filas"| TM
    Client -->|"REST monitoramento / logs / alertas"| TM
```

### Microsserviços

| Serviço | Porta | Descrição |
| --- | --- | --- |
| **`device-management`** | `8080` | Cadastro e ciclo de vida de sensores (CRUD, ativação e desativação), integrando via REST com o serviço de monitoramento. |
| **`temperature-processing`** | `8081` | Ingestão das leituras de temperatura enviadas pelos sensores (`text/plain`), geração de UUIDv7 e publicação na exchange do RabbitMQ. |
| **`temperature-monitoring`** | `8082` | Consumo das leituras de temperatura, persistência de histórico (`TemperatureLog`), controle de estado de monitoramento e avaliação de alertas (`minTemperature` / `maxTemperature`). |

## Tecnologias Utilizadas

- **Java 21** & **Gradle** (via Gradle Wrapper)
- **Spring Boot 3.4.3** (`spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-amqp`)
- **RabbitMQ 3** (`rabbitmq:3-management` via Docker Compose, com plugins `rabbitmq_management`, `rabbitmq_shovel` e `rabbitmq_shovel_management`)
- **H2 Database** (armazenamento em arquivo com console web habilitado)
- **Hypersistence TSID 2.1.4** (identificadores TSID para sensores)
- **Java UUID Generator 5.1.0** (geração de UUIDv7 baseado em tempo para registros de temperatura)
- **Lombok** & **Apache Commons Lang3**

## Estrutura do Repositório

```text
algasensors/
├── configs/
│   └── rabbitmq/
│       └── enabled_plugins          # Plugins habilitados no broker RabbitMQ
├── microservices/
│   ├── device-management/           # Serviço de gestão de dispositivos (:8080)
│   ├── temperature-processing/      # Serviço de ingestão de temperaturas (:8081)
│   └── temperature-monitoring/      # Serviço de monitoramento, logs e alertas (:8082)
├── docker-compose.yml               # Container do RabbitMQ com painel de gerenciamento
└── README.md
```

## Pré-requisitos

- **Java 21** (JDK 21)
- **Docker** e **Docker Compose** (para subir o RabbitMQ)

## Como Executar

### 1. Subir o RabbitMQ

Na raiz do projeto, execute:

```bash
docker compose up -d
```

- **Broker AMQP:** `localhost:5672`
- **RabbitMQ Management UI:** `http://localhost:15672`
- **Usuário / Senha:** `rabbitmq` / `rabbitmq`

### 2. Iniciar os Microsserviços

Em terminais separados, execute cada microsserviço usando o Gradle Wrapper.

**Linux / macOS:**

```bash
# Terminal 1 - device-management (porta 8080)
cd microservices/device-management && ./gradlew bootRun

# Terminal 2 - temperature-processing (porta 8081)
cd microservices/temperature-processing && ./gradlew bootRun

# Terminal 3 - temperature-monitoring (porta 8082)
cd microservices/temperature-monitoring && ./gradlew bootRun
```

**Windows (PowerShell / CMD):**

```powershell
# Terminal 1 - device-management (porta 8080)
cd microservices\device-management; .\gradlew.bat bootRun

# Terminal 2 - temperature-processing (porta 8081)
cd microservices\temperature-processing; .\gradlew.bat bootRun

# Terminal 3 - temperature-monitoring (porta 8082)
cd microservices\temperature-monitoring; .\gradlew.bat bootRun
```

### 3. Executar os Testes

Em cada microsserviço:

```bash
./gradlew test
```

*(No Windows, utilize `.\gradlew.bat test`.)*

## Endpoints Principais

### `device-management` (`http://localhost:8080`)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api/sensors` | Lista sensores de forma paginada |
| `GET` | `/api/sensors/{sensorId}` | Busca um sensor pelo TSID |
| `GET` | `/api/sensors/{sensorId}/detail` | Retorna dados do sensor + status de monitoramento |
| `POST` | `/api/sensors` | Cadastra um novo sensor (inicia desabilitado) |
| `PUT` | `/api/sensors/{sensorId}` | Atualiza os dados de um sensor |
| `DELETE` | `/api/sensors/{sensorId}` | Remove o sensor e desabilita o monitoramento |
| `PUT` | `/api/sensors/{sensorId}/enable` | Habilita o sensor e ativa o monitoramento |
| `DELETE` | `/api/sensors/{sensorId}/enable` | Desabilita o sensor e desativa o monitoramento |

### `temperature-processing` (`http://localhost:8081`)

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/api/sensors/{sensorId}/temperatures/data` | Recebe uma leitura numérica de temperatura (`Content-Type: text/plain`) e publica no RabbitMQ |

### `temperature-monitoring` (`http://localhost:8082`)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/api/sensors/{sensorId}/monitoring` | Consulta o status do monitoramento e última temperatura |
| `PUT` | `/api/sensors/{sensorId}/monitoring/enable` | Habilita o monitoramento do sensor |
| `DELETE` | `/api/sensors/{sensorId}/monitoring/enable` | Desabilita o monitoramento do sensor |
| `GET` | `/api/sensors/{sensorId}/temperatures` | Lista o histórico paginado de temperaturas do sensor |
| `GET` | `/api/sensors/{sensorId}/alert` | Consulta a regra de alerta do sensor |
| `PUT` | `/api/sensors/{sensorId}/alert` | Cria ou atualiza limites (`minTemperature`, `maxTemperature`) |
| `DELETE` | `/api/sensors/{sensorId}/alert` | Remove a regra de alerta do sensor |

### Exemplo Rápido de Fluxo

1. **Cadastrar um sensor** (`device-management`):

   ```bash
   curl -X POST http://localhost:8080/api/sensors \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Sensor Sala 01",
       "ip": "127.0.0.1",
       "location": "Rack A",
       "protocol": "HTTP",
       "model": "ALGA-T1"
     }'
   ```

2. **Habilitar o sensor e seu monitoramento** (substitua `{sensorId}` pelo `id` retornado):

   ```bash
   curl -X PUT http://localhost:8080/api/sensors/{sensorId}/enable
   ```

3. **Configurar alerta de temperatura** (`temperature-monitoring`):

   ```bash
   curl -X PUT http://localhost:8082/api/sensors/{sensorId}/alert \
     -H "Content-Type: application/json" \
     -d '{
       "minTemperature": 10.0,
       "maxTemperature": 30.0
     }'
   ```

4. **Enviar uma leitura de temperatura** (`temperature-processing`):

   ```bash
   curl -X POST http://localhost:8081/api/sensors/{sensorId}/temperatures/data \
     -H "Content-Type: text/plain" \
     -d "25.4"
   ```

5. **Consultar detalhes ou histórico de temperaturas**:

   ```bash
   curl http://localhost:8080/api/sensors/{sensorId}/detail
   curl http://localhost:8082/api/sensors/{sensorId}/temperatures
   ```

## Mensageria (RabbitMQ)

- **Exchange (Fanout):** `temperature-processing.temperature-received.v1.e`
- **Filas ligadas à exchange:**
  - `temperature-monitoring.process-temperature.v1.q`: atualiza a última leitura do sensor e grava o histórico de temperaturas quando o monitoramento está habilitado. Possui **Dead Letter Queue** configurada em `temperature-monitoring.process-temperature.v1.dlq`.
  - `temperature-monitoring.alerting.v1.q`: avalia se a temperatura recebida atingiu ou ultrapassou `minTemperature` / `maxTemperature`.
- **Política de consumo (`temperature-monitoring`):** concorrência `2-3`, `prefetch: 4` e retry automático (`max-attempts: 3`, intervalo inicial de `10s`, multiplicador `2`, máximo `20s`).

## Banco de Dados (H2)

Os serviços `device-management` e `temperature-monitoring` utilizam H2 persistido em arquivo no diretório home do usuário (`~`):

| Serviço | JDBC URL | Console H2 |
| --- | --- | --- |
| `device-management` | `jdbc:h2:file:~/algasensors-device-management-db;CASE_INSENSITIVE_IDENTIFIERS=TRUE;` | `http://localhost:8080/h2-console` |
| `temperature-monitoring` | `jdbc:h2:file:~/algasensors-temperature-monitoring-db;CASE_INSENSITIVE_IDENTIFIERS=TRUE;AUTO_SERVER=TRUE` | `http://localhost:8082/h2-console` |

- **Usuário:** `sa`
- **Senha:** `123`
