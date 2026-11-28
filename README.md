# Blog Django

Proyecto base de un blog web desarrollado con Django.

## Descripción

Este proyecto incluye una aplicación llamada `posts` y una primera interfaz web con páginas HTML, navegación y estilos CSS.

## Funcionalidades

- Página de inicio.
- Página Acerca de.
- Menú de navegación.
- Templates con herencia.
- Archivo CSS personalizado.

## Instalación

Clonar el repositorio:

```bash
git clone https://github.com/Jesander2022/blog_django.git
```

Entrar a la carpeta:

```bash
cd blog_django
```

Crear un entorno virtual:

```bash
python3 -m venv venv
```

Activar el entorno virtual:

```bash
source venv/bin/activate
```

Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Ejecutar el proyecto

Iniciar el servidor:

```bash
python manage.py runserver
```

Abrir en el navegador:

```text
http://127.0.0.1:8000/
```

## Rutas disponibles

- `/`: página de inicio.
- `/acerca/`: información sobre el autor y el proyecto.

## Estructura principal

- `posts/views.py`: contiene las views de inicio y acerca.
- `posts/urls.py`: contiene las rutas de la aplicación.
- `posts/templates/posts/`: contiene los templates HTML.
- `posts/static/posts/css/`: contiene el archivo CSS.
- `blog_project/urls.py`: conecta las rutas de la app con el proyecto.

## Aplicaciones

- `posts`: aplicación principal para manejar las publicaciones del blog.