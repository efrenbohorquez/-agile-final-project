# Agile Final Project

Repositorio de código fuente para un proyecto tipo **Catálogo de Productos** con enfoque **Agile** (historias de usuario, criterios de aceptación y trabajo por issues).

> Nota: este README es una base inicial. Actualízalo cuando el código y la arquitectura estén definidos (endpoints, estructura de carpetas, variables de entorno, etc.).

---

## Descripción

Este proyecto busca implementar un **backend** (Python **Flask**) para gestionar un catálogo de productos, con persistencia en **MongoDB** y capacidades de búsqueda/consulta usando **Elasticsearch** (según aplique).

---

## Objetivos

- Construir una API para gestionar productos (CRUD).
- Mantener el trabajo organizado usando issues e historias de usuario.
- Definir criterios de aceptación en formato Gherkin.
- Facilitar despliegue y ejecución local con instrucciones claras.

---

## Stack / Tecnologías

- **Python** + **Flask**
- **MongoDB**
- **Elasticsearch** (opcional/según alcance)
- GitHub Issues + Templates (User Stories)

---

## Cómo trabajar (Agile)

Este repositorio incluye un template de historia de usuario:

- `.github/ISSUE_TEMPLATE/user-story.md`

### Formato de User Story
- **As a** [role/user]  
- **I need** [functionality]  
- **So that** [benefit/value]

### Acceptance Criteria (Gherkin)
```gherkin
Given ...
When ...
Then ...
```

---

## Instalación (propuesta)

> Ajusta estos pasos cuando exista el código y los archivos reales (por ejemplo `requirements.txt`).

1. Clona el repositorio:
   ```bash
   git clone https://github.com/efrenbohorquez/-agile-final-project.git
   cd -agile-final-project
   ```

2. (Opcional recomendado) Crea un entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # macOS/Linux
   # .venv\Scripts\activate    # Windows
   ```

3. Instala dependencias (cuando estén definidas):
   ```bash
   pip install -r requirements.txt
   ```

---

## Variables de entorno (ejemplo)

Crea un archivo `.env` (o configura variables en tu entorno):

- `FLASK_ENV=development`
- `MONGO_URI=mongodb://localhost:27017/<db_name>`
- `ELASTICSEARCH_URL=http://localhost:9200`

---

## Ejecución (propuesta)

Ejemplo típico con Flask (ajustar cuando exista `app.py` / `wsgi.py`):

```bash
flask run --host=0.0.0.0 --port=5000
```

---

## Estructura del repositorio (actual)

- `.github/ISSUE_TEMPLATE/user-story.md` — Template para historias de usuario.

---

## Roadmap (ejemplo)

- [ ] Definir modelo de datos para `Product`
- [ ] Crear endpoints CRUD
- [ ] Integrar MongoDB
- [ ] Agregar búsqueda (Elasticsearch) si aplica
- [ ] Pruebas (unitarias / integración)
- [ ] Documentación de API (OpenAPI/Swagger)

---

## Contribución

1. Crea un issue (idealmente usando el template de User Story).
2. Crea una rama por feature: `feature/<nombre>`
3. Abre un Pull Request con descripción y evidencia (tests, screenshots, etc.)

---

## Licencia

Por definir.
