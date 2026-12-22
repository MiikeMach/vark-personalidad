# Brújula — VARK y Personalidad

Plataforma web académica para la aplicación, evaluación y análisis de cuestionarios de preferencias de aprendizaje y perfiles de personalidad.

**Python · Django · PostgreSQL · JavaScript**

## Descripción

Brújula es un proyecto académico colaborativo desarrollado para centralizar la gestión de estudiantes, cuestionarios, evaluaciones y resultados mediante una plataforma web y un panel administrativo personalizado.

## Funcionalidades

- Gestión de estudiantes y grupos escolares.
- Administración de usuarios, roles y permisos.
- Gestión de cuestionarios, preguntas y opciones.
- Aplicación de evaluaciones VARK y personalidad.
- Cálculo y almacenamiento de resultados.
- Tablero de estadísticas individuales y grupales.
- Generación de reportes PDF.
- Constructor visual de cuestionarios en modo de demostración.
- API HTTP para la integración de funcionalidades.

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Backend | Python, Django 5.2 |
| Frontend | HTML, CSS, JavaScript |
| Base de datos | PostgreSQL |
| Persistencia | Django ORM y migraciones |
| Reportes | ReportLab |
| Pruebas | Django TestCase y SimpleTestCase |
| Control de versiones | Git y GitHub |

## Arquitectura

El sistema utiliza una arquitectura web de tres capas y un monolito modular en Django.

```mermaid
flowchart TD
    A[Presentación - Web y administración] --> B[Aplicación - Django y API]
    B --> C[Persistencia - PostgreSQL]
```

La aplicación separa las responsabilidades de cuestionarios, estudiantes, evaluaciones, puntuaciones, resultados, administración y API.

## Mis contribuciones

Como integrante del equipo de desarrollo, participé en:

- Integración de frontend, backend y API.
- Implementación de reglas de negocio y validaciones.
- Procesamiento y persistencia de resultados.
- Integración de pruebas automatizadas.
- Correcciones de seguridad.
- Coordinación técnica, documentación y entrega final.

## Resultados de pruebas

El informe técnico registra **141 pruebas automatizadas aprobadas**, sin fallos ni errores en la última ejecución documentada.

Las pruebas incluyen servicios de negocio, autenticación, API, cálculos de puntuaciones, generación de reportes y panel administrativo.

[Consultar informe de pruebas](docs/05_pruebas.md)

## Instalación local

Requisitos:

- Python 3.10 o superior.
- PostgreSQL.
- Git.

```powershell
git clone https://github.com/MiikeMach/vark-personalidad.git
cd vark-personalidad

python -m venv .venv
.\.venv\Scripts\Activate.ps1

pip install -r requirements.txt
Copy-Item .env.example .env
```

Configura las variables de entorno y una base de datos local antes de ejecutar:

```powershell
python manage.py migrate
python manage.py cargar_demo
python manage.py createsuperuser
python manage.py runserver
```

Acceso local: http://127.0.0.1:8000/

Consulta la [guía de instalación completa](docs/06_implementacion_uso.md).

## Documentación

| Documento | Enlace |
| --- | --- |
| Análisis de requerimientos | [Consultar](docs/01_analisis_requerimientos.md) |
| Diseño y arquitectura | [Consultar](docs/02_dise%C3%B1o_arquitectura.md) |
| Modelo físico de base de datos | [Consultar](docs/03_modelo_fisico_bd.md) |
| Programación | [Consultar](docs/04_programacion.md) |
| Pruebas | [Consultar](docs/05_pruebas.md) |
| Implementación y uso | [Consultar](docs/06_implementacion_uso.md) |
| Guía funcional | [Consultar](docs/GUIA_FUNCIONAL.md) |
| Referencia de la API | [Consultar](docs/anexos/A_api_referencia.md) |
| Limitaciones conocidas | [Consultar](docs/anexos/C_limitaciones_y_trabajo_futuro.md) |

## Estado del proyecto

Proyecto académico finalizado en noviembre de 2026, desarrollado con fines educativos.

Se conserva como evidencia de aprendizaje, desarrollo colaborativo, arquitectura de software y pruebas automatizadas.

No está destinado a su utilización en producción. Presenta limitaciones conocidas de autenticación, autorización y protección de datos. Las demostraciones deben realizarse con datos ficticios y los cuestionarios de ejemplo no constituyen instrumentos psicológicos validados.
