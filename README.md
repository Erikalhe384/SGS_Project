# SGS — Sistema de Gestión de Seguridad

Proyecto de titulación de Ingeniería de Software (UNEMI, 2026).

SGS es un sistema web de control de acceso a áreas de trabajo. En cada marcada de ingreso o salida, toma una foto con la cámara y la analiza con **visión por computadora** para comprobar si la persona lleva el **equipo de protección personal (EPP)** que exige el área: casco, mandil y guantes. Si falta un elemento obligatorio, el acceso se rechaza y se avisa por notificación y correo.

## Funcionalidades

**Marcaje biométrico con IA**
- Captura de la foto desde el navegador y análisis con tres modelos **YOLO (Ultralytics)** entrenados para detectar casco, mandil y guantes. Cada modelo usa su propio umbral de confianza.
- Configuración por área de los EPP obligatorios. Un registro queda *Aprobado* solo si se detectan todos los requeridos.
- Historial de ingresos y salidas por área, con la foto y lo que detectó la IA.

**Gestión y seguimiento**
- Notificaciones dentro del sistema y correos HTML cuando se rechaza un acceso.
- Solicitudes con evidencia adjunta, que el director revisa y aprueba o rechaza.
- Dashboards de marcadas, concurrencia por área, personal y solicitudes.
- Reportes en Excel generados en segundo plano: personas, áreas, plantilla por área y grupos.
- Auditoría de cambios sobre personas.

**Administración**
- Personas, áreas y asignación de personal.
- Catálogos geográficos: país, provincia y cantón.
- Permisos por grupos y módulos, con menú dinámico según el usuario.

## Tecnologías

| Capa | Herramientas |
| :--- | :--- |
| Backend | Python, Django 5.2 |
| Base de datos | PostgreSQL (psycopg2) |
| Inteligencia artificial | Ultralytics YOLO, PyTorch, OpenCV |
| Reportes | openpyxl, Polars |
| Frontend | Plantillas de Django, HTML, CSS, JavaScript |
| Configuración | python-decouple (`.env`) |

## Estructura

```
SGS_Project/
├── Apps/
│   ├── Administracion/   # personas, áreas, catálogos, módulos, dashboards, auditoría
│   ├── Biometrico/       # marcaje, configuración de EPP y modelos YOLO (ia_models*/best.pt)
│   ├── Notificaciones/   # notificaciones internas y correos HTML
│   └── Solicitudes/      # solicitudes y su revisión por el director
├── core/                 # modelos base, utilidades y reportes en Excel
├── SGS_Project/          # settings, urls, middleware
└── templates/            # plantillas compartidas
```

## Puesta en marcha

Requiere Python 3.10 o superior y PostgreSQL.

```bash
cd SGS_Project
python -m venv .venv
# Windows: .venv\Scripts\activate   ·   Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Crea un archivo `.env` dentro de `SGS_Project/` con estas variables:

```env
DB_NAME=sgs
DB_USERNAME=postgres
DB_PASSWORD=tu_contraseña
DB_HOST=localhost
DB_PORT=5432
EMAIL_USER=correo@gmail.com
EMAIL_PASSWORD=contraseña_de_aplicación
```

Luego:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Abre http://127.0.0.1:8000. Para el marcaje, el navegador necesita permiso para usar la cámara.

## Autores

Proyecto desarrollado en equipo por:

- **Erick Calle** — [@Erikalhe384](https://github.com/Erikalhe384) (commits como `ErickCalle458`)
- [@mariachevez](https://github.com/mariachevez)

Repositorio original: [mariachevez/SGS_Project](https://github.com/mariachevez/SGS_Project).
