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

### Generate enc key

```bash
./brwcli secret genKey
```

## env

dotenv file setup

```bash
DB_HOST=
DB_PORT=
DB_USER=
DB_PASSWORD=
DB_DATABASE=
# enable|disable
DB_SSLMODE=

# Random string value
CSRF_KEY=
# true|false
CSRF_SECURE=

# 32 byte string
ENC_KEY=
```
