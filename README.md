# Django Blog

Blog simple desarrollado con **Django**. Permite crear, editar y publicar posts, agregar comentarios y manejar autenticación de usuarios.

## Funcionalidades

* Registro de usuarios
* Login / Logout
* Crear, editar y eliminar posts
* Guardar posts como borrador
* Publicar posts
* Agregar y moderar comentarios
* Panel de administración (Django Admin)

## Tecnologías

* Python
* Django
* PostgreSQL
* Bootstrap

## Instalación

1. Clonar el repositorio:

```bash
git clone https://github.com/tu-usuario/tu-repo.git
cd tu-repo
```

2. Crear entorno virtual:

```bash
python -m venv env
source env/bin/activate
```

3. Instalar dependencias:

```bash
pip install -r requirements.txt
```

4. Configurar base de datos en `settings.py`:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "franco",
        "USER": "franco",
        "PASSWORD": "franco",
        "HOST": "localhost",
    }
}
```

5. Aplicar migraciones:

```bash
python manage.py migrate
```

6. Crear superusuario:

```bash
python manage.py createsuperuser
```

7. Ejecutar el servidor:

```bash
python manage.py runserver
```

Abrir en el navegador:

```
http://127.0.0.1:8000/
```

## Estructura básica

* `core/` → app principal del blog
* `templates/` → templates HTML
* `static/` → archivos estáticos

## Autor

Franco
