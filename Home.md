## Configurações

### Swagger
http://service/swagger-ui/index.html

### Portas

- Config: 8888
- Discovery: 8761
- Gateway: 8080
- Identity: 8081
- Scheduler: 8082
- Mail: 8083

### Serviços
- Config Server
    - Config Server
- Discovery
    - Eureka Server
    - Config Client
- Identity
    - Eureka Client
    - Config Client
    - Banco de Dados: PostgreSQL
- Scheduler
    - Eureka Client
    - Config Client
    - Banco de Dados: MySQL