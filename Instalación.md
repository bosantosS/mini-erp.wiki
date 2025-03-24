# 📄 Descripción

Instrucciones detalladas para instalar y configurar el proyecto en un entorno de desarrollo.

Contenido sugerido:
Requisitos previos: Python, PostgreSQL, Git, etc.

## Clonar el repositorio:

```bash
git clone https://github.com/tu_usuario/mini-erp.git
```

## Configurar entorno virtual

```bash
python -m venv mini-erp
source env/bin/activate  # Mac/Linux
mini-erp\Scripts\activate     # Windows
```

## Instalar dependencias:

```bash
pip install -r requirements.txt
```

## Ejecutar migraciones y servidor:

```bash
python manage.py migrate
python manage.py runserver
```