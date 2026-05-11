# Plantilla

---

## Project Structure

```
├── .claude/
│   ├── hooks.yaml
│   └── settings.json
├── data/
│   ├── docs/
│   ├── procesados/
│   ├── results/         #usually sensitive data
│   └── ...
├── docker/...
├── outputs/...
├── src/
│   ├── data/...         #sensitive data
│   ├── utils/
│   │    └── ...
│   └── main.py
├── .env.example         #sensitive data
├── .gitignore
├── AGENTS.md
├── docker-compose.yml
├── project_name.py
├── pyproject.toml
├── README.md
└── TAREAS.md
```

---

## Requirements

- Python 3.11+
- [Poetry](https://python-poetry.org/)
- 

---

## Local Workflow (Poetry)

### 1. Install dependencies

```bash
poetry install
```

### 2. Configure environment

```bash
cp .env.example .env
# edit .env 
```
