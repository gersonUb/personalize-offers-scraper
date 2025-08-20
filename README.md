# Personalize Offers

Proyecto con arquitectura limpia, organizado en **frontend**, **API** y **domain**.

---

## 📂 Estructura del proyecto

```
personalize-offers/
├─ apps/
│   └─ web/                  # Frontend (React + Vite + Tailwind + TS)
├─ api/                       # Capa de presentación / FastAPI
│   ├─ pyproject.toml
│   ├─ poetry.lock
│   ├─ .venv/                 # Entorno virtual (opcional, si in-project)
│   ├─ src/api/
│   │   ├─ __init__.py
│   │   ├─ main.py            # Instancia FastAPI
│   │   ├─ routes/            # Rutas
│   │   ├─ schemas/           # Pydantic models para requests/responses
│   │   └─ services/          # Lógica que llama a domain
│   └─ tests/                 # Tests unitarios
├─ domain/                    # Lógica de negocio, DB y scraping
│   ├─ pyproject.toml
│   ├─ poetry.lock
│   ├─ .venv/                 # Entorno virtual in-project
│   ├─ src/domain/
│   │   ├─ __init__.py
│   │   ├─ models/            # SQLModel / Pydantic models
│   │   ├─ scraper/           # Scraping
│   │   └─ services/          # Lógica de negocio
│   └─ tests/                 # Tests unitarios
└─ README.md
```

---

## 🛠 Prerrequisitos

- Python >= 3.11  
- Node.js >= 18  
- npm o yarn  
- Poetry >= 1.5  
- Navegadores para Playwright (`chromium`, `firefox`, `webkit`)  

💡 **Tip VSCode**: Abrir la carpeta raíz (`personalize-offers/`) y usar **Workspaces** para manejar frontend, API y domain simultáneamente.

---

## ⚡ Configuración rápida

### 1️⃣ Backend (`domain`)

```bash
cd domain
poetry install
poetry run playwright install   # Solo la primera vez
poetry run pytest               # Para correr tests
```

### 2️⃣ API (`api`)

```bash
cd api
poetry install
# Crear archivo .env si es necesario
poetry run uvicorn src.api.main:app --reload
poetry run pytest               # Para tests
```

> API por defecto en `http://127.0.0.1:8000`

### 3️⃣ Frontend (`apps/web`)

```bash
cd apps/web
npm install     # o yarn
npm run dev     # o yarn dev
```

> Frontend por defecto en `http://localhost:5173`

---

## 📦 Dependencias principales

### Domain
- SQLAlchemy, SQLModel, Pydantic, asyncpg  
- BeautifulSoup4, Playwright  
- Pytest (dev)

### API
- FastAPI, Uvicorn, HTTPX  
- Python-dotenv  
- Pytest (dev)

### Frontend
- React, Vite, TailwindCSS, TypeScript

---

## ✅ Buenas prácticas

- Seguir arquitectura limpia: `domain` separado de `api` y `apps/web`  
- La API interactúa con `domain` para toda la lógica de negocio  
- Mantener los tests en `tests/` dentro de cada proyecto  
- Usar `.env` para variables sensibles  
- Commit de `poetry.lock` para reproducibilidad

---

## 💡 Tips

- Abrir la raíz en VSCode y usar **terminal integrada** para cada proyecto (`domain`, `api`, `apps/web`)  
- Usar `poetry run` para ejecutar scripts dentro del entorno virtual  
- Mantener frontend, API y domain versionados y separados para facilitar despliegues y CI/CD

