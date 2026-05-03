# Sistema Web para la Georreferenciación y Consulta de Escenarios Deportivos en Risaralda

Proyecto de Grado — Ingeniería de Software  
Politécnico Grancolombiano Institución Universitaria  
**Fecha:** Marzo — Julio 2026

---

## Descripción

Plataforma web para la consulta, localización y visualización de escenarios deportivos (canchas, parques, gimnasios, coliseos) en el departamento de Risaralda, Colombia. Permite a ciudadanos, instituciones y entes gubernamentales acceder a información actualizada sobre la infraestructura deportiva mediante un mapa interactivo y filtros avanzados.

---

## Tecnologías

| Capa | Tecnología |
|------|-----------|
| Frontend | React + Vite (JavaScript) |
| Backend | Node.js + Express |
| Base de datos | MySQL |
| Mapas | Leaflet.js |
| Autenticación | JWT + bcrypt |
| Metodología | SCRUM |

---

## Estructura del proyecto

```
Proyecto_Escenarios_Deportivos/
├── frontend/               # Aplicación React + Vite
├── backend/
│   └── src/
│       ├── controllers/    # Lógica de negocio
│       ├── routes/         # Endpoints de la API REST
│       ├── models/         # Modelos de base de datos
│       └── middlewares/    # Autenticación JWT, validaciones
├── database/               # Scripts SQL (esquema y datos semilla)
├── docs/
│   └── diagramas/          # Diagramas ER, arquitectura, wireframes
└── README.md
```

---

## Módulos del sistema

- **Sprint 1** — Autenticación y registro de escenarios
- **Sprint 2** — Mapa interactivo y búsqueda/filtros
- **Sprint 3** — Reportes y estadísticas
- **Sprint 4** — Experiencia de usuario y ajustes finales

---

## Instalación local

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Configura las variables en .env
node src/index.js
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## Variables de entorno

Ver `backend/.env.example` para la lista completa de variables requeridas.

---

## Integrantes

| Nombre | Sede | Módulo principal |
|--------|------|-----------------|
| Oscar Julián Valencia Ramírez | Risaralda (Virtual) | Búsqueda y filtrado |
| Gustavo de Jesús Vergel Arellano | Cartagena de Indias (Virtual) | Mapa interactivo |

**Asesora:** Natalia Martínez Rojas

---

## Licencia

Proyecto académico — Politécnico Grancolombiano 2026
