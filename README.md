# To-do List Management

This project is an API-first web application for managing to-do tasks. It was built for Web-Technologien I and demonstrates a small 3-layer architecture with a Vue.js SPA frontend, a Flask backend, and SQLite persistence. Users can create, edit, archive, filter and delete todos, and the list page shows simple statistics.

## Technology Stack

- API specification: OpenAPI 3.0 in `backend/openapi.yaml`
- Backend: Flask with Python
- Database: SQLite
- Frontend: Vue.js 3 SPA
- Frontend routing: Vue Router
- Frontend styling: Bootstrap 5
- API communication: `fetch()` with `async/await`

## Architecture

The project is a simple modular monolith with three clear layers:

```text
Presentation layer: Vue.js SPA
Logic layer: Flask routes and todo service
Data layer: SQLite database through a repository module
```

The backend is split into:

- `routes.py`: HTTP endpoints and response mapping
- `todo_service.py`: validation and business logic
- `todo_repository.py`: SQLite CRUD operations
- `database.py`: connection and table initialization

## API-first Approach

The API contract is documented in [`backend/openapi.yaml`](backend/openapi.yaml). The Flask routes implement the endpoints described there, and the Vue frontend calls the REST API instead of storing the main data locally.

When the backend is running, the OpenAPI file is also available at:

```text
http://localhost:5000/api/openapi.yaml
```

## Project Documentation

Additional project documentation:

| Document | Purpose |
|---|---|
| [project-concept.md](docs/project-concept.md) | User stories, acceptance criteria, and API concept |
| [presentation-outline.md](docs/presentation-outline.md) | Suggested structure for the final presentation PDF |
| [live-demo-guide.md](docs/live-demo-guide.md) | Step-by-step Live-Demo flow and fallback plan |

## Project Structure

```text
.
backend/
  Dockerfile
  app.py
  routes.py
  todo_service.py
  todo_repository.py
  database.py
  openapi.yaml
  requirements.txt
frontend/
  package.json
  vite.config.js
  index.html
  src/
    main.js
    App.vue
    router/
    services/
    views/
    assets/
nginx/
  Dockerfile
  nginx.conf
  certs/
docs/
  project-concept.md
  presentation-outline.md
  live-demo-guide.md
docker-compose.yml
.gitignore
README.md
```

## Backend Setup

Create and activate a virtual environment:

```bash
cd backend
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

macOS/Linux:

```bash
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

The backend runs at:

```text
http://localhost:5000
```

**Local development only:** `python app.py` enables Flask's development debugger and listens on all interfaces. For a demo on this computer only, you can instead run `python -m flask --app app run --host 127.0.0.1 --port 5000` from `backend/` without enabling debug mode. Do not expose the [Flask development server](https://flask.palletsprojects.com/en/stable/debugging/) to the internet.

The root route also returns a short JSON message for presentation:

```text
GET http://localhost:5000/
```

## Backend Tests

The backend tests use `pytest` and an isolated temporary SQLite database. They do not use or modify the local `backend/todos.db` file.

Install backend dependencies, including the test dependencies:

```bash
cd backend
pip install -r requirements.txt
```

Run the tests:

```bash
pytest
```

Run the tests with a coverage report:

```bash
pytest --cov=. --cov-report=term-missing --cov-report=html
```

The terminal output shows line coverage with missing lines. The HTML coverage report is generated at:

```text
backend/coverage/html/index.html
```

The test suite covers:

- Flask API integration tests with the Flask test client
- create, list, get, update, patch status, archive, filter, statistics, validation, not found, and delete behavior
- service-layer validation for required fields, allowed status values, archive values, patch behavior, and statistics calculation

## Frontend Setup

Keep the Flask backend running on port `5000` and open a second terminal at the repository root. Install the dependencies from the committed lockfile and start the Vue development server:

```bash
cd frontend
npm ci
npm run dev
```

The frontend usually runs at:

```text
http://127.0.0.1:5173
```

Vite forwards `/api` requests to `http://127.0.0.1:5000`. To check the connection, open [http://127.0.0.1:5173/api/health](http://127.0.0.1:5173/api/health) in your browser. You should see `{"status":"ok"}`. If the check fails, make sure Flask is running before retrying. Use the port printed by Vite if `5173` is already taken.

The Vue app uses these routes:

| Route | Purpose |
|---|---|
| `/` | Redirects to `/todos` |
| `/todos` | List, filter, complete, and delete todos |
| `/todos/new` | Create a new todo |
| `/todos/:id` | View and edit one todo |
| `/about` | Project and architecture information |

Bootstrap is imported in `frontend/src/main.js`. API calls are centralized in `frontend/src/services/todoApi.js` and use clean Promise handling with `async/await`. Views load backend data with Vue lifecycle hooks such as `onMounted()`.

The todo workflow supports these statuses:

```text
todo
in_progress
done
```

Todos can also be archived and restored. Archived todos are hidden from the active list by default and can be shown with the archive filter.

## Reverse Proxy and HTTPS Setup

This project includes an nginx reverse proxy setup for the HTTPS assignment.

In this setup:

- nginx serves the built Vue frontend.
- nginx redirects HTTP requests on port `80` to HTTPS on port `443`.
- HTTPS terminates at nginx with a local self-signed certificate.
- nginx forwards `/api/` requests to the Flask backend over plain HTTP inside the Docker network.
- Flask still runs as an HTTP service and does not handle HTTPS directly.

From the repository root, generate a local self-signed certificate with `localhost` as its Subject Alternative Name (SAN). Use OpenSSL with `-addext` support (OpenSSL 1.1.1 or later).

```powershell
$env:OPENSSL_CONF='NUL'
openssl req -x509 -nodes -days 365 -newkey rsa:2048 `
  -keyout nginx/certs/localhost.key `
  -out nginx/certs/localhost.crt `
  -subj "/C=DE/ST=NRW/L=Bielefeld/O=WebTech/OU=Development/CN=localhost" `
  -addext "subjectAltName=DNS:localhost"
```

macOS/Linux:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout nginx/certs/localhost.key \
  -out nginx/certs/localhost.crt \
  -subj "/C=DE/ST=NRW/L=Bielefeld/O=WebTech/OU=Development/CN=localhost" \
  -addext "subjectAltName=DNS:localhost"
```

The generated certificate and key are ignored by Git:

```text
nginx/certs/localhost.crt
nginx/certs/localhost.key
```

Start the Docker Compose setup:

```bash
docker compose up --build
```

Open the app:

```text
https://localhost/
```

The supplied Compose configuration publishes nginx's ports on the host's network interfaces by default. Keep this classroom demo on a trusted network; HTTPS alone does not make it production-ready. If you only need local access, use an up-to-date Docker Engine and change the nginx port mappings to `127.0.0.1:80:80` and `127.0.0.1:443:443` in `docker-compose.yml` (see [Docker port publishing](https://docs.docker.com/engine/network/port-publishing/)).

The SAN makes the certificate match `localhost`, but it is still self-signed and not trusted by the browser. A trust warning is expected for this local development setup.

For the following curl checks on Windows PowerShell, use `curl.exe` instead of `curl` (Windows PowerShell 5.1 aliases `curl` to `Invoke-WebRequest`).

Check the HTTP to HTTPS redirect:

```bash
curl -I http://localhost
```

Check the API through nginx:

```bash
curl -k https://localhost/api/todos
curl -k https://localhost/api/todos/stats
```

The `-k` option skips certificate verification for this local self-signed demo only; do not use it for production HTTPS.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health` | Health check |
| `GET` | `/` | API welcome message (direct Flask server on port 5000 only) |
| `GET` | `/api/openapi.yaml` | OpenAPI document |
| `GET` | `/api/todos` | List non-archived todos by default; filter archived todos explicitly |
| `GET` | `/api/todos/stats` | Read simple todo statistics |
| `GET` | `/api/todos/{id}` | Read one todo |
| `POST` | `/api/todos` | Create a todo |
| `PUT` | `/api/todos/{id}` | Replace/update a todo |
| `PATCH` | `/api/todos/{id}` | Partially update a todo |
| `DELETE` | `/api/todos/{id}` | Delete a todo |

By default, `GET /api/todos` uses `status=all` and `archived=false`. Here `status=all` means all statuses, not both archive states. Use `archived=true` to list only archived todos; `archived=all` is not supported. To retrieve both archive states, make one request for each. Filters can be combined, for example `/api/todos?status=done&archived=true` returns archived, completed todos.

Optional filters for `GET /api/todos`:

```text
?status=all
?status=todo
?status=in_progress
?status=done
?archived=false
?archived=true
?priority=high
?dueDate=2026-05-20
?dueBefore=2026-05-31
?dueAfter=2026-05-01
?q=project
```

## Database

The Flask backend creates the SQLite `todos` table when it starts. The database location depends on how you run the app:

- **Local Flask:** `backend/todos.db` by default (ignored by Git). Set `TODO_DATABASE_PATH` to use a different file.
- **Docker Compose:** `/data/todos.db` inside the `backend` container, stored in the `backend_data` named volume. It is separate from the local Flask database.

From the same Compose project, `docker compose down` stops and removes the containers but keeps the database volume. Do not add `--volumes` if you want to keep your todos: [that option removes the named volume](https://docs.docker.com/reference/cli/docker/compose/down/).

## Example Request

Against the direct Flask server (Bash, macOS/Linux):

```bash
curl -X POST http://localhost:5000/api/todos \
  -H "Content-Type: application/json" \
  -d "{\"title\":\"Check OpenAPI\",\"priority\":\"high\",\"status\":\"in_progress\",\"dueDate\":\"2026-05-20\"}"
```

Windows PowerShell alternative:

```powershell
$body = @{ title = 'Check OpenAPI'; priority = 'high'; status = 'in_progress'; dueDate = '2026-05-20' } | ConvertTo-Json -Compress
Invoke-RestMethod -UseBasicParsing -Method Post -Uri 'http://localhost:5000/api/todos' -ContentType 'application/json' -Body $body
```
