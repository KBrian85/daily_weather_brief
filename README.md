# Personal Daily Weather Brief (Go)



## Web App

This repo includes a minimal web UI so you can view the project in a browser.

### Run locally
```bash
go mod tidy
go run ./cmd/web
```
Then open: `http://localhost:8080`

Offline demo mode:
```bash
BRIEF_USE_MOCK=1 go run ./cmd/web
```

### Deploy to Render
This project includes `render.yaml` so Render can build and start the web service automatically.

If deploying via the Render dashboard, use:
- **Build Command:** `go build -o app ./cmd/web`
- **Start Command:** `./app`

For a stable demo without relying on internet weather calls, set:
- `BRIEF_USE_MOCK=1` (Render → Service → Environment)

