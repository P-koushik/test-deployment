# Express MongoDB TypeScript Template

## Run

```bash
npm install
cp .env.example .env
npm run dev
```

## Run with Docker

Set your external MongoDB connection in the ignored `.env` file, then start the
API container:

```bash
docker compose up --build
```

The API is available at `http://localhost:4000`. Check it with:

```bash
curl http://localhost:4000/health
```

Run in the background with `docker compose up --build -d`. View logs with
`docker compose logs -f api`, and stop the stack with `docker compose down`.
Values in `.env` provide the external MongoDB URI and can override the host port,
database name, allowed CORS origin, and log format.

To build only the API image (for deployment to a platform with an external
MongoDB instance):

```bash
docker build -t express-mongodb-api .
docker run --rm -p 4000:4000 \
  -e MONGODB_URI='mongodb://your-mongodb-host:27017/appdb' \
  express-mongodb-api
```

## Docker development with live reload

Start the development stack in the foreground:

```bash
npm run docker:dev
```

`compose.dev.yaml` mounts the local project into the API container and runs the
existing `npm run dev` watcher. Saving a file under `src/` therefore restarts the
API automatically. Press `Ctrl+C` in that same terminal to stop the API service.
The `clear` command only clears terminal text; it does not stop containers.

Other convenience commands are:

```bash
npm run docker:up     # production-style stack in the background
npm run docker:logs   # follow API logs
npm run docker:down   # stop and remove the stack's containers
```

## Structure

- `src/app.ts`: Express app setup
- `src/server.ts`: bootstraps database and HTTP server
- `src/config/`: environment and database config
- `src/controllers/`: route handlers
- `src/middleware/`: error handling and 404 handling
- `src/models/`: Mongoose models
- `src/routes/`: API routes
