# Deliverable 3: MVP

## 1. Architecture & Data




### 1.1. Deployment Diagram

<img width="1452" height="902" alt="Diagramaahorasi drawio" src="https://github.com/user-attachments/assets/1440deb9-868e-459e-b450-98861212acab" />

| Nodo | Tipo UML | Tecnologías |
|---|---|---|
| Client device | «device» | PC / laptop / smartphone |
| Web browser | «execution environment» | Chrome / Firefox / Edge, HTML5 + CSS3 (formularios multipart para subir archivos) |
| Development machine (localhost) | «device» | Windows / macOS / Linux, Python 3.10+ (3.12+ si se usa Django 6.x), pip |
| Django development server | «execution environment» | Django >=5.0,<6.2 (proyecto generado con 6.1.1), `manage.py runserver` (WSGI, TCP 8000), Django ORM, Django Templates, Django Admin |
| Pillow | «component» | Pillow >=10.0 (manejo de imágenes, `ImageField`) |
| python-dotenv | «component» | python-dotenv >=1.0 (carga el archivo `.env`) |
| `db.sqlite3` | «artifact» | SQLite 3 (`django.db.backends.sqlite3`) |
| `static/` | «artifact» | CSS y logo de la marca (`STATICFILES_DIRS`) |
| `.env` | «artifact» | `DJANGO_SECRET_KEY`, `EMAIL_BACKEND`, `DEFAULT_FROM_EMAIL` (no se sube al repositorio) |
| `media/` | «artifact» | `MEDIA_ROOT`: `profile_photos/`, `resumes/`, `student_documents/`, `application_resumes/` |
| SMTP server (opcional) | «device» | Solo si `EMAIL_BACKEND` apunta a SMTP; correos de recuperación de contraseña |
| GitHub / PyPI | «device» | Instalación: `git clone` y `pip install -r requirements.txt` (HTTPS) |

**Rutas de comunicación:** navegador → servidor Django por HTTP/1.1 (TCP 8000); servidor → archivos locales (SQLite, `static/`, `.env`, `media/`) por E/S de archivos; servidor → SMTP (opcional, STARTTLS, TCP 587).

**Cambios realizados**
- **[NUEVO]** Artefacto `media/` para archivos subidos: carga de CV (FR-12), fotos de perfil, documentos del estudiante y copia del CV por postulación.
- **[NUEVO]** Pillow >=10.0 en `requirements.txt` (requerido por `ImageField`).
- **[NUEVO]** python-dotenv >=1.0 y archivo `.env` para la configuración.
- **[NUEVO]** Flujo de recuperación de contraseña: el correo sale por consola por defecto; nodo SMTP opcional.
- **[NUEVO]** Aprobación de empresas por un administrador.
- **[NUEVO]** Páginas de error 404/403/500 personalizadas y logo de la marca en `static/`.
- **[MODIFICADO]** Versiones explícitas (Django >=5.0,<6.2) y notación UML corregida; se agregaron los nodos de instalación (GitHub y PyPI).
- **Sin cambios:** SQLite, `runserver` en el puerto 8000, `DEBUG=True`, `ALLOWED_HOSTS=['*']`. El sprint no exige servidor real.


---

### 1.2. Component Diagram

<img width="2673" height="1278" alt="unihire_diagrams(2)-Component Diagram drawio(2)" src="https://github.com/user-attachments/assets/72c9242e-e333-40e5-a572-e43e7dc6dc83" />





**Visión general de la arquitectura:** UniHire es una aplicación Django renderizada en servidor (patrón MVT). El navegador envía peticiones HTTP; las vistas de cada app aplican las reglas de negocio, consultan la base de datos mediante el ORM y devuelven HTML generado con plantillas. Hay tres módulos (apps): `core`, `accounts` y `jobs`.

- **Core (`core`):** páginas públicas y layout compartido. Provee `home`, `about` y `session_user` (información de sesión para todas las plantillas). Requiere `auth session` de Accounts.
- **Accounts (`accounts`):** usuarios y autenticación. Provee `login` (con correo o nombre de usuario), `logout`, `register student`, `register company`, `password reset`, `profile`, `company profile`, `user models` (CustomUser, Student, StudentDocument, Company), `company approval` y `auth session`.
- **Jobs (`jobs`):** vacantes y postulaciones. Provee `job list`, `job detail`, `apply job`, `create job`, `edit job`, `delete job`, `update application status`, `company dashboard`, `student dashboard` y `upload resume`. Requiere `user models`, `company approval` y `auth session` de Accounts.

**Cambios realizados**
- **[NUEVO]** Accounts: `password reset` y `company profile`.
- **[NUEVO]** Jobs: `upload resume` (FR-12).
- **[NUEVO]** Accounts: `company approval`; las empresas deben ser aprobadas antes de publicar vacantes o ver postulantes.
- **[MODIFICADO]** Dirección de la dependencia: los dashboards viven en Jobs, por lo que Jobs requiere Accounts. Se eliminó la dependencia anterior "Accounts consume Jobs".
- **[MODIFICADO]** `login` acepta correo o usuario; `user models` ahora incluye CustomUser y StudentDocument; `update application status` registra decisiones finales con nota e historial.
- **Sin cambios:** Core (`home`, `about`, `session_user`).

---

### 1.3. Data Model

<img width="1742" height="881" alt="Diagrama sin título drawio" src="https://github.com/user-attachments/assets/dc984d0b-4fd5-4b84-9ab8-9456d47291ef" />




| Entidad | Campos principales |
|---|---|
| **accounts.CustomUser** [NUEVA] | PK `id`, `email` (único), `username` (único, sin distinguir mayúsculas), `password`, `role` (student / company), `is_active`, `is_staff`, `created_at` |
| **accounts.Student** | PK `id`, FK `user` (1..1), `name`, `email`, `university`, `career`, `semester`, `skills`, `certifications`, `profile_photo`, `resume_filename` (archivo), `created_at` |
| **accounts.StudentDocument** [NUEVA] | PK `id`, FK `student`, `file`, `uploaded_at` |
| **accounts.Company** | PK `id`, FK `user` (1..1), `company_name`, `email`, `profile_photo`, `verification_status` (pending / approved / rejected), FK `reviewed_by`, `reviewed_at`, `rejection_reason`, `created_at` |
| **jobs.Job** | PK `id`, FK `company`, `title`, `description`, `required_skills`, `location`, `job_type`, `created_at` |
| **jobs.Application** | PK `id`, FK `student`, FK `job`, `status`, `applied_at`, `decided_at`, `resume` (copia al postular), `decision_note`, `seen_by_student`. Único (`student`, `job`) |

**Relaciones:** CustomUser 1..1 Student; CustomUser 1..1 Company (`user` admite nulo); CustomUser 1..N Company (`reviewed_by`); Student 1..N StudentDocument; Student 1..N Application; Company 1..N Job; Job 1..N Application.

**Cambios realizados**
- **[NUEVO]** `CustomUser` (`AUTH_USER_MODEL`): login por correo o usuario; la contraseña pasó aquí y se eliminó de Student y Company.
- **[NUEVO]** `StudentDocument`: archivos adicionales por estudiante.
- **[MODIFICADO]** `Student`: `user`, `certifications`, `profile_photo`, `resume_filename`, `created_at`.
- **[MODIFICADO]** `Company`: `user`, `profile_photo`, estado de verificación y datos de revisión.
- **[MODIFICADO]** `Job`: `description`, `created_at`; `required_skill` pasó a `required_skills`.
- **[MODIFICADO]** `Application`: fechas, copia del CV, nota de decisión y `seen_by_student`; las decisiones finales no se pueden cambiar.

---

## 2. Corporate Image


 ## 2.1 Logo: 

<img width="258" height="227" alt="Logo_Unihire-removebg-preview" src="https://github.com/user-attachments/assets/7288bcea-8f5c-4902-a71d-abc915f21b23" />

---

## 2.2 Eslogan:
"*Skills matched, future launched*"
## 2.3 Color Palette
 
| Color | Hex Code | Text Color |
|---|---|---|
| Navy Blue | `#243B80` | White |
| Ink Blue | `#172033` | White |
| Coral | `#ED7657` | Black |
| Cream | `#F5F7F2` | Black |
| Soft Gray Blue | `#E4E7EF` | Black |
 
**Typography:** Space Grotesk (headings) and DM Sans (body text).
 
## 2.4 Integrated Visual Identity
 
The colors and identity we chose for UniHire are inspired by the idea of trust and a fresh start. Navy blue is our primary color: it conveys professionalism and reliability, which matter both to students looking for their first opportunity and to companies looking for talent, and it is also the main color of our logo. Coral works as an accent that brings energy and highlights key words and calls to action, while the cream background, the dark ink blue and the soft gray blue keep the interface neutral and easy to read, so users can follow every step on our website without distraction.


## 2.5 Screenshots

<img width="1600" height="811" alt="Inicio" src="https://github.com/user-attachments/assets/d65f7dfb-3833-4a24-961d-f61a0205f82e" />

---

<img width="1600" height="807" alt="Login" src="https://github.com/user-attachments/assets/73c66be5-c131-4436-9391-4eb9ef133694" />

---

<img width="1600" height="809" alt="WhatsApp Image 2026-10-15 at 12 17 35 AM" src="https://github.com/user-attachments/assets/9bac59a9-6ccb-4ff8-8045-6abdf5408a5e" />

# 3 Repository

**Repository:** https://github.com/Blodox12/UniHire_PI1_20262

**Required libraries:** [requirements.txt](https://github.com/Blodox12/UniHire_PI1_20262/blob/main/requirements.txt)

**README:**[readme.md](https://github.com/Blodox12/UniHire_PI1_20262/blob/main/README.md)

# 4 Video


## 5.1 Backlog

The backlog is managed with GitHub Issues and the **UniHire** project board (one view per sprint).

- Issues: https://github.com/Blodox12/UniHire_PI1_20262/issues
- Project board: https://github.com/users/Blodox12/projects/7

## 5.2 Weekly Meetings

Recorded on the [Weekly Meetings](https://github.com/Blodox12/UniHire_PI1_20262/wiki/Weekly-Meetings) page. 
