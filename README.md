# WordPress — CV de Daniel Silva (Ficha 6 de ES, parte C)

Aplicação multi-contentor com **WordPress**, **MySQL** e **phpMyAdmin**, montada com Docker Compose.
O site contém o meu CV.

## Acessos

| Serviço | Endereço | Utilizador | Password |
|---|---|---|---|
| Site WordPress | http://localhost (porta **80**) | — | — |
| Administração (wp-admin) | http://localhost/wp-admin/ | `LEI-129859` | `!j2yyT^JyOV%x&ji#h` |
| phpMyAdmin | http://localhost:8081 (porta **8081**) | `root` | valor de `MYSQL_ROOT_PASSWORD` no `.env` |

## Estrutura

```
WordPress/
|-- docker-compose.yml   <- os 3 contentores e a rede "back"
|-- .env.example         <- modelo das passwords da base de dados
|-- db/
|   `-- backup.sql       <- mysqldump da base de dados "wordpress"
|-- wp-content/          <- temas, plugins e uploads
`-- README.md
```

## Como executar

1. Copiar `.env.example` para `.env` (as passwords da base de dados).
2. Na pasta do projeto:
   ```
   docker compose up -d
   ```
3. Na primeira execução (volume `db_data` vazio), o MySQL importa automaticamente
   `db/backup.sql`, por isso o site já aparece com o CV, sem nova instalação.

Para recomeçar do zero (apaga a base de dados do volume e volta a importar o backup):
```
docker compose down -v
docker compose up -d
```

## Atualizar o backup da base de dados

```
docker compose exec db sh -c 'mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --set-gtid-purged=OFF wordpress > /docker-entrypoint-initdb.d/backup.sql'
```
(A pasta `db/` está montada em `/docker-entrypoint-initdb.d`, por isso o ficheiro aparece logo em `db/backup.sql`.)
