Welcome to the golang-mysql wiki!

* CMD

`docker-compose up -d --build`

`docker logs -f golang_react`でたちあがったら、`http://localhost:8080/`にアクセス.



* migratetion

`docker exec -it golang_app go run migrate.go`



* 初期データ投入

`docker exec -it golang_db bash`

`mysql -udbuser -pdbpassword world < docker-entrypoint-initdb.d/world.sql`

投入出来たらmigratetion