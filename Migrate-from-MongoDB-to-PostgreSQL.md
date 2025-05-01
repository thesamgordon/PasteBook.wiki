## 🐘 Add PostgreSQL to `docker-compose.yml`

Add the following service:

```yaml
  postgres:
    image: postgres:latest
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=pastebook
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
    networks:
      - pastebook-network
    restart: always
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 2s
      timeout: 2s
      retries: 5
```

Also, update the `volumes` section to include `postgres-data`:

```yaml
volumes:
  minio-data:
  mongodb-data:
  postgres-data:
```

---

## ⚙️ Add Migration Service

Include the following migration service to handle data transfer:

```yaml
  migration:
    image: ghcr.io/loudbooks/pastebook-migration
    container_name: pastebook-migration
    environment:
      MONGO_URI: mongodb://mongo:27017/pastebook
      POSTGRES_URI: postgres://postgres:postgres@postgres:5432/pastebook
      S3_ACCESS_KEY_ID: minioadmin
      S3_SECRET_ACCESS_KEY: minioadmin
      S3_ENDPOINT: http://minio:9000
      S3_BUCKET: pastebook
    depends_on:
      - mongo
      - minio
      - postgres
      - backend
    networks:
      - pastebook-network
    command: ["python", "migrate.py"]
```

---

## 🔧 Update Backend Configuration

Modify the `backend` service to use PostgreSQL:

```yaml
  backend:
    image: ghcr.io/loudbooks/pastebook-backend:latest
    container_name: pastebook-backend
    restart: always
    environment:
      - POSTGRES_URI=postgres://postgres:postgres@postgres:5432/pastebook
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - pastebook-network
```

---

## 🚀 Run the Migration

Start the migration process and attach to its logs:

```bash
docker compose up --attach migration
```

✅ **Watch the console output.**  
Look for the message:  
**`Migration completed`**

> [!WARNING]
> Ensure all pastes have been successfully migrated **before proceeding.**  
> The next step will remove **all MongoDB and Minio data.**

---

## 🧹 Cleanup

Once confirmed, you can remove the following:

- MinIO image
- MongoDB image
- Migration image
- Their attached volumes (`minio-data`, `mongodb-data`)

---

## 🟢 Restart PasteBook

To bring PasteBook back online without orphaned containers:

```bash
docker compose up -d --remove-orphans
```
