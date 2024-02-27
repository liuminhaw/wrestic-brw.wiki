Welcome to the wrestic-brw wiki!

## Migration
```bash
goose postgres "user=postgres password=yourpassword host=localhost port=5432 dbname=postgres sslmode=disable" status
goose postgres "user=postgres password=yourpassword host=localhost port=5432 dbname=postgres sslmode=disable" up
```

## wrestic-brw cli
### Command build
```bash
go build -o brwcli ./cobra
```
### Init admin user
```bash
./brwcli admin create
```