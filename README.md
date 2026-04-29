# Simple Social

This repo contains:

- a FastAPI backend in `app/app.py`
- a Streamlit frontend in `app/frontend.py`

## Local run

1. Copy `.env.example` to `.env` and fill in the ImageKit values.
2. Start the API:

```bash
uv run uvicorn app.app:app --host 0.0.0.0 --port 8000 --reload
```

3. In a second terminal, start the frontend:

```bash
API_BASE_URL=http://localhost:8000 uv run streamlit run app/frontend.py
```

## Render deployment

This repo includes `render.yaml` for a two-service deployment:

- `simple-social-api` for FastAPI
- `simple-social-frontend` for Streamlit
- `simple-social-db` for Postgres

Set these environment variables on Render:

- `IMAGEKIT_PRIVATE_KEY`
- `IMAGEKIT_PUBLIC_KEY`
- `IMAGEKIT_URL`
- `API_BASE_URL`

`API_BASE_URL` on the frontend should be set to your deployed backend URL, for example:

```text
https://simple-social-api.onrender.com
```
