# Deliverable 2: Solution design + Functionality preview
 
## 1. Architecture & Data
 
### 1.1. Deployment Diagram
 

<img width="1360" height="1200" alt="unihire_deployment_diagram" src="https://github.com/user-attachments/assets/1e6678b2-203c-4d2c-8df0-e7f9ab049118" />

 
**«device» Navegador web**

Cliente (Student / Company). Renderiza HTML5 + CSS3. Se comunica con el servidor vía HTTP (puerto 8000).
 
**«device» Máquina de desarrollo (localhost)** — Python 3.10+ · Django 5.x/6.x
 
- **«execution environment» Servidor Django**: ejecutado con `manage.py runserver` (WSGI, puerto 8000). `DEBUG = True` (entorno de desarrollo). ORM: Django ORM. Autenticación por sesiones de servidor. Apps instaladas: `core`, `accounts`, `jobs`.
- **«artifact» Archivos locales**: `db.sqlite3` (motor `django.db.backends.sqlite3`, ruta `BASE_DIR/db.sqlite3`) y `static/css` (`STATICFILES_DIRS`). El servidor lee y escribe sobre estos archivos.
**Notas técnicas**
- Middleware activo: `SecurityMiddleware`, `SessionMiddleware`, `CommonMiddleware`, `CsrfViewMiddleware`, `AuthenticationMiddleware`, `MessageMiddleware`, `XFrameOptionsMiddleware`.
- Motor de plantillas: Django Templates (`APP_DIRS = True`), con contexto extra `session_user` (app `core`).
- Autenticación: sesiones de servidor (cookies), `LOGIN_URL = /login/`.
- Advertencia (solo entorno académico): `DEBUG = True`, `ALLOWED_HOSTS = ['*']`, `SECRET_KEY` de ejemplo — no usar en producción.
### 1.2. Component Diagram
 
<img width="1541" height="800" alt="Componentes" src="https://github.com/user-attachments/assets/86b1b50e-7aca-4220-9c08-d952980b9dc5" />

 
- **Page** (`core`): páginas públicas del sitio. Provee las interfaces `home`, `about` y `session_user` (información de sesión disponible para el resto de la aplicación).
- **Jobs** (`jobs`): empleos y postulaciones. Provee `job list`, `job detail`, `apply job`, `create job`, `edit job`, `delete job`, `update application status`, `company dashboard` y `student dashboard`. Depende de `login` (interfaz requerida de `Accounts`) para proteger sus vistas.
- **Accounts** (`accounts`): usuarios y autenticación. Provee `login`, `logout`, `register students`, `register company`, `profile`, `user models` y `auth session`. Consume las interfaces de `Jobs` (`job list`, `job detail`, `apply job`) para construir los dashboards de estudiante y empresa.
### 1.3. Data Model
 
<img width="823" height="526" alt="Datamodel-Unihire(1)" src="https://github.com/user-attachments/assets/8aed6d92-0c15-4b1f-9363-2097d8c4afe2" />


 
- **accounts.Company** (`Pk ID`, `company_name`, `email`, `password`) — 1 empresa publica N empleos.
- **accounts.Student** (`PK id`, `name`, `email`, `password`, `university`, `career`, `semester`, `skills`) — 1 estudiante envía N postulaciones.
- **jobs.Job** (`Pk ID`, `title`, `required_skill`, `location`, `job_type`, `FK company`) — 1 empleo recibe N postulaciones.
- **jobs.Application** (`PK id`, `status`, `FK student`, `FK job`).
## 2. Mockups
 
<img width="2400" height="1240" alt="unihire_mockups_publico_auth" src="https://github.com/user-attachments/assets/6844c187-2803-4008-b90c-098c485097c0" />

 
*Home, login, registro de estudiante y registro de empresa.*
 
<img width="2400" height="1240" alt="unihire_mockups_flujo_student" src="https://github.com/user-attachments/assets/588b17b9-8766-4afb-9675-a8c78906deed" />

*Perfil, búsqueda/filtrado de vacantes, detalle de vacante y dashboard del estudiante (recomendadas y mis aplicaciones).*
 
<img width="2400" height="620" alt="unihire_mockups_flujo_company" src="https://github.com/user-attachments/assets/56242428-e2d8-4cd7-9ab7-9b83dbd53a59" />

 
*Publicar vacante, listado de mis vacantes y revisión de aplicantes.*

 
## 3. Repository
 
Repositorio: [https://github.com/Blodox12/UniHire_PI1_20262](https://github.com/Blodox12/UniHire_PI1_20262)
 
## 4. Video
 
Video: https://www.youtube.com/watch?v=0pjKsBSJn2Q
