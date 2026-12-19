# Atlas · Sistema de Gestión Empresarial

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat&logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?style=flat&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-Cobertura%20%2F%20Tests-C21325?style=flat&logo=jest&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-Quality_Gate-F3702A?style=flat&logo=sonarqube&logoColor=white)

Sistema de gestión empresarial (**Caso A · ISY1102 · Calidad y seguridad en el
desarrollo de software**). Permite a usuarios registrados (por empresas)
gestionar clientes, contratos y documentos asociados, administrar usuarios y
roles internos, auditar acciones y garantizar el cumplimiento de normativa de
protección de datos y estándares de seguridad.

> 🎓 **Proyecto académico (ISY1102).** El backend fue construido
> **intencionalmente vulnerable** para practicar análisis estático (SAST),
> dinámico (DAST), análisis de dependencias (SCA) y hardening.

---

## 🏗️ Arquitectura

Monorepo con frontend y backend independientes orquestados por Docker:

```
┌─────────────────────────┐        ┌─────────────────────────┐
│  FRONTEND (React 19)    │  HTTP  │  BACKEND (Node + Express)│
│  MUI + Tailwind + Vite  │ ─────▶ │  API REST + JWT + Swagger│
│  Nginx (prod)           │        │  Multer (uploads)        │
└─────────────────────────┘        └───────────┬─────────────┘
                                               │
                                               ▼
                                    ┌─────────────────────┐
                                    │  PostgreSQL 15      │
                                    │  (volumen persistente)│
                                    │  dump-atlas          │
                                    └─────────────────────┘
```

- **Frontend:** SPA en React 19 + Vite con MUI, servida por Nginx en producción.
- **Backend:** API REST en Node/Express con autenticación JWT, roles, subida de
  documentos (Multer) y documentación Swagger.
- **Base de datos:** PostgreSQL 15 en contenedor, inicializada con dump SQL y
  healthcheck.

---

## 📁 Estructura

```
atlas/
├── BACKEND/
│   ├── src/          # API Express (app.js, rutas: auth, roles, ...)
│   ├── tests/        # Pruebas Jest + cobertura
│   ├── sql/          # dump-atlas.sql + init-db.sh
│   ├── uploads/      # Archivos subidos (se excluyen del repo)
│   ├── Dockerfile
│   └── package.json
├── FRONTEND/
│   ├── src/          # SPA React (componentes, páginas, hooks)
│   ├── public/
│   ├── nginx.conf    # Config de Nginx para producción
│   ├── Dockerfile
│   └── package.json
├── docker-compose.yml
├── Jenkinsfile       # Pipeline DevSecOps (ISY1102)
├── sonar-project.properties  # Config de SonarQube
└── package.json      # Scripts raíz (install/start)
```

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | React 19 · Vite · MUI 7 · Tailwind · React Router · Axios · React Hook Form |
| Backend | Node.js · Express 4 · JWT (jsonwebtoken) · Multer · Swagger UI · Morgan |
| Base de datos | PostgreSQL 15 |
| DevOps | Docker · Docker Compose · Nginx · Jenkins · SonarQube |
| Calidad | Jest (cobertura) · ESLint · SAST/SCA/DAST · Quality Gate |

![Express](https://img.shields.io/badge/Express-4-000000?style=flat&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-auth-D63AFF?style=flat&logo=jsonwebtokens&logoColor=white)

---

## 🚀 Instalación y ejecución

### Con Docker (recomendado)

```bash
# 1. Clonar y entrar
git clone https://github.com/danibhern/atlas.git
cd atlas

# 2. Crear el archivo .env (ver valores por defecto abajo)

# 3. Levantar todos los servicios
docker compose up -d
```

| Servicio | URL / Acceso |
|---|---|
| Frontend | `http://localhost:3350` |
| Backend (API) | `http://localhost:4450` |
| PostgreSQL | `localhost:15432` · DB `atlas` · user `postgres` / pass `postgres` |

### Variables de entorno (`.env`)

| Variable | Valor por defecto | Descripción |
|---|---|---|
| `JWT_SECRET` | *(definir una)* | Llave para firmar tokens de sesión |
| `PORT_POSTGRES` | `15432` | Puerto expuesto de la BD |
| `PORT_BACKEND` | `4450` | Puerto expuesto de la API |
| `PORT_FRONTEND` | `3350` | Puerto expuesto del cliente |

> ⚠️ **Nunca subas el `.env` real al repositorio** (ya está en `.gitignore`).
> La `JWT_SECRET` mostrada en el README original debe considerarse comprometida
> y rotarla si se reutiliza en algún entorno.

### Manual (sin Docker)

```bash
npm run install    # instala dependencias de backend y frontend

npm run start-backend   # API en http://localhost:4000
npm run start-frontend  # cliente en http://localhost:5173 (vite dev)
```

---

## ✅ Calidad y pruebas

```bash
# Backend (cobertura Jest)
cd BACKEND && npm test

# Lint del frontend
cd FRONTEND && npm run lint

# SCA (falla si hay vulnerabilidades críticas)
cd BACKEND && npm run audit:gate
```

El pipeline de Jenkins (`Jenkinsfile`) ejecuta: checkout → build → tests +
cobertura → SAST/SCA en paralelo → (Quality Gate SonarQube opcional) → imagen
Docker → deploy staging → smoke test.

### SonarQube (opcional)

Configurado en `sonar-project.properties`. Para habilitarlo, pasa el parámetro
`EJECUTAR_SONARQUBE=true` al pipeline.

---

## 🔐 Seguridad

- Autenticación con **JWT** y control de **roles internos** por empresa.
- Subida de documentos restringida (**Multer**).
- El backend contiene vulnerabilidades **intencionales** para práctica de
  seguridad ofensiva/defensiva (ISY1102); en producción deben corregirse.

---

## 📄 Licencia

MIT — ver archivo [LICENSE](LICENSE) si se agrega.