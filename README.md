# azuresql-container-grafana
Exemplo de uso da nova imagem Docker para Azure SQL (via Docker Compose), com um ambiente de monitoramento criado com a stack Grafana.

Criando um container via **docker run**:

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=TestandoSenhaForteAqui123!" -p 1433:1433 --name azure-sql-container -d  mcr.microsoft.com/mssql/azure-sql-db-server:latest
```
