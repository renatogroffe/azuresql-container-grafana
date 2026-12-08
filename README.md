# azuresql-container-grafana
Exemplo de uso da nova imagem Docker para Azure SQL (via Docker Compose), com um ambiente de monitoramento criado com a stack Grafana.

Azure SQL Database container image repository: **https://github.com/microsoft/azure-sql-database-container**

Criando um container via **docker run**:

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=TestandoSenhaForteAqui123!" -p 1433:1433 --name azure-sql-container -d  mcr.microsoft.com/mssql/azure-sql-db-server:latest
```

Imagem LGTM da Grafana (testes): **https://github.com/grafana/docker-otel-lgtm**

Microsoft SQL Server Dashboard - Grafana: **https://grafana.com/grafana/dashboards/21378-microsoft-sql-server-dashboard/**
