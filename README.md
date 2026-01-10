# Go Todo API

A simple todo REST API built with Go and PostgreSQL.

## SnapDeploy Configuration

- **Language**: GO
- **Install Command**: `go mod download`
- **Build Command**: `go build -o app`
- **Run Command**: `./app`
- **Require Database**: Yes

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | Health check |
| GET | `/todos` | List all todos |
| POST | `/todos` | Create a todo |
| GET | `/todos/{id}` | Get a todo |
| PUT | `/todos/{id}` | Update a todo |
| DELETE | `/todos/{id}` | Delete a todo |

## Example Usage

```bash
# Create a todo
curl -X POST https://your-app.snap-deploy.com/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Go"}'

# List todos
curl https://your-app.snap-deploy.com/todos

# Update a todo
curl -X PUT https://your-app.snap-deploy.com/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete a todo
curl -X DELETE https://your-app.snap-deploy.com/todos/1
```


