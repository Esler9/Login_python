# Proyecto Django - Aplicación Web con Login y Dashboard

Este es un proyecto Django completo con sistema de autenticación (login, registro, logout) y un dashboard protegido.

## Características

- 🔐 Sistema de autenticación completo
  - Login de usuarios
  - Registro de nuevos usuarios
  - Logout
  - Protección de rutas con decoradores
- 📊 Dashboard interactivo
- 🎨 Interfaz moderna y responsive
- 💬 Sistema de mensajes flash
- 🔒 Seguridad implementada con CSRF protection

## Estructura del Proyecto

```
Login_python/
├── webapp/                 # Configuración principal del proyecto
│   ├── settings.py        # Configuración de Django
│   ├── urls.py            # URLs principales
│   └── wsgi.py
├── authentication/         # App de autenticación
│   ├── views.py           # Vistas de login, registro, logout
│   └── urls.py            # URLs de autenticación
├── dashboard/             # App del dashboard
│   ├── views.py           # Vista del dashboard
│   └── urls.py            # URLs del dashboard
├── templates/             # Plantillas HTML
│   ├── base.html
│   ├── authentication/
│   │   ├── login.html
│   │   └── register.html
│   └── dashboard/
│       └── dashboard.html
├── static/                # Archivos estáticos
│   └── css/
│       └── style.css
├── venv/                  # Entorno virtual
├── manage.py
├── requirements.txt
└── README.md
```

## Instalación y Configuración

### 1. Activar el entorno virtual

```bash
source venv/bin/activate
```

### 2. Instalar dependencias (si es necesario)

```bash
pip install -r requirements.txt
```

### 3. Crear un superusuario para acceder al admin de Django

```bash
python manage.py createsuperuser
```

### 4. Ejecutar el servidor de desarrollo

```bash
python manage.py runserver
```

## Uso

### URLs disponibles

- **`/`** - Redirige automáticamente al dashboard (requiere login)
- **`/auth/login/`** - Página de inicio de sesión
- **`/auth/register/`** - Página de registro
- **`/auth/logout/`** - Cerrar sesión
- **`/dashboard/`** - Dashboard principal (protegido)
- **`/admin/`** - Panel de administración de Django

### Crear usuarios

Hay dos formas de crear usuarios:

1. **Desde la interfaz web**: Accede a `/auth/register/` y completa el formulario
2. **Desde el admin**: Accede a `/admin/` con el superusuario

### Flujo de la aplicación

1. El usuario accede a la aplicación
2. Si no está autenticado, es redirigido al login
3. Puede iniciar sesión o registrarse
4. Al autenticarse, accede al dashboard
5. Puede cerrar sesión cuando lo desee

## Tecnologías Utilizadas

- **Django 4.2.26** - Framework web
- **SQLite** - Base de datos (por defecto)
- **HTML5/CSS3** - Frontend
- **Python 3** - Lenguaje de programación

## Características de Seguridad

- ✅ Protección CSRF en todos los formularios
- ✅ Validación de contraseñas robusta
- ✅ Rutas protegidas con `@login_required`
- ✅ Redirecciones automáticas según el estado de autenticación
- ✅ Mensajes de error y éxito para el usuario

## Personalización

### Cambiar el idioma y zona horaria

Edita `webapp/settings.py`:

```python
LANGUAGE_CODE = 'es-es'
TIME_ZONE = 'America/Mexico_City'
```

### Modificar estilos

Los estilos CSS están en `static/css/style.css`. Puedes personalizarlos según tus necesidades.

### Agregar más funcionalidades al dashboard

Edita `dashboard/views.py` y `templates/dashboard/dashboard.html` para agregar nuevas características.

## Desarrollo

Para continuar desarrollando:

1. Activa el entorno virtual
2. Crea nuevas apps con `python manage.py startapp nombre_app`
3. Registra las apps en `INSTALLED_APPS` en `settings.py`
4. Crea modelos, vistas y templates según necesites
5. Ejecuta migraciones con `python manage.py makemigrations` y `python manage.py migrate`

## Soporte

Para más información sobre Django, visita la [documentación oficial](https://docs.djangoproject.com/).

## Autor

Proyecto creado para aprendizaje y desarrollo web con Django.
