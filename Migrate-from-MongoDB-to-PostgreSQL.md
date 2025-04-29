First, you'll need to add PostgreSQL as a container in `docker-compose.yml`:

```yml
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
      interval: 10s
      timeout: 5s
      retries: 5
```

As well as add a volume:

```yml
volumes:
  minio-data:
  mongodb-data:
  postgres-data:
```

Next, you'll need to add the migration service:
```yml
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

Finally, update the backend to use our new database:
```yml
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

Now we can initiate the migration.
Run the following:
```bash
docker compose up --attach migration
```

Watch for console output. If everything completes successfully, you should see a "Migration completed" message.

> [!WARNING]
> Ensure all your pastes are present before continuing. The following step removes the old MongoDB data.


You can now delete the Minio image, MongoDB image, and the migration image, as well as their attached volumes.

Once deleted, to bring PasteBook back online, run the following:
```bash
docker compose up -d --remove-orphans
```