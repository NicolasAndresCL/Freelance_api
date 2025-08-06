# 🧠 Freelance Project Management API

API REST modular para gestionar proyectos freelance, propuestas, contratos y pagos simulados. Desarrollada con Django + DRF, JWT, documentación bilingüe y despliegue multiplataforma.

---

## 🚀 Features principales

- 🔐 Autenticación JWT con roles (`cliente`, `freelancer`, `admin`)
- 📁 CRUD completo de proyectos, propuestas y contratos
- 💬 Mensajería interna por proyecto
- 💸 Simulación de pagos y dashboard de KPIs
- 📄 Documentación Swagger bilingüe con override visual
- 🧪 Tests automatizados con `pytest` y cobertura
- 🐳 Docker-ready y deployable en PythonAnywhere, Railway o escritorio

---

## 🧱 Estructura del proyecto
```
freelance_api/ 
├── apps/ 
│      ├── users/ 
│      ├── projects/ 
│      ├── proposals/ 
│      ├── contracts/ 
│      ├── payments/ 
│      ├── messaging/ 
│      └── dashboard/ 
├── config/ 
│       ├── settings/ 
│       │       └── base.py 
│       ├── urls.py 
│       └── wsgi.py / asgi.py 
├── docs/ 
├── tests/ 
├── manage.py 
├── .env 
├── .gitignore 
└── README.md
```

---

## ⚙️ Instalación local

```bash
git clone https://github.com/tuusuario/freelance-api.git
cd freelance-api
python -m venv venv
source venv/bin/activate  # o venv\Scripts\activate en Windows
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py runserver
```

---

## 🔐 Autenticación JWT
Registro y login con djangorestframework-simplejwt

Endpoints protegidos por rol

Refresh y blacklist opcional

## 📄 Documentación interactiva
Swagger: /api/schema/swagger-ui/

Redoc: /api/schema/redoc/

Especificación OpenAPI: /api/schema/

## 🧪 Testing
```bash
pytest --cov=apps
```
Tests por módulo

Fixtures para usuarios y proyectos

Cobertura visual con htmlcov/

## 🐳 Docker (opcional)
```bash
docker-compose up --build
PostgreSQL + Django + admin
```
Variables desde .env

## 🧠 Git hook para entorno automático
```bash
# .git/hooks/post-checkout
#!/bin/bash
if [ "$1" == "dev" ]; then
  cp .env.dev .env
elif [ "$1" == "prod" ]; then
  cp .env.prod .env
fi
```

## 📦 Despliegue multiplataforma
🌐 Web: PythonAnywhere, Railway, Render

🖥️ Escritorio: PyQt o Tauri + API REST

📱 Frontend opcional: React, Next.js o Flutter

## 🧑‍💻 Autor
Nicolás Andrés Cano Leal Backend Developer especializado en Django, DRF, FastAPI y automatización CI/CD. 📍 Rancagua, Chile — Visa vigente para EE.UU. 📧 contacto: [tu-email] 🌐 portafolio: [tu-web]

## 🌍 English version
This project is a modular freelance management API built with Django REST Framework. It includes JWT authentication, project tracking, proposals, contracts, and simulated payments. Designed for scalability, documentation, and deployment across platforms.