# 🛡️ IRIS · Gestión de incidentes de seguridad

**Laboratorio de W4lterSec** · DFIR · Investigación y seguimiento de incidentes

IRIS permite organizar el trabajo de respuesta a incidentes en torno a casos. Este repositorio presenta mi laboratorio mediante dos capturas y facilita el acceso al proyecto oficial para quien quiera instalarlo.

[**⬇ Descargar IRIS desde su repositorio oficial**](https://github.com/dfir-iris/iris-web) · [**📖 Guía oficial de instalación**](https://docs.dfir-iris.org/latest/getting_started/)

## 1. Acceso a la plataforma

**Punto de interés: el inicio de sesión.** La primera captura muestra la identidad visual de IRIS y el formulario de acceso al entorno del laboratorio. Los campos de usuario y contraseña aparecen ocultos.

[![IRIS: pantalla de acceso, con el formulario de inicio de sesión a la derecha](iris-acceso.png)](iris-acceso.png)

> **Dónde mirar:** en el lado derecho están el usuario, la contraseña y el botón **Sign In**. Pulsa la imagen para verla a tamaño completo.

## 2. Panel de investigación y gestión de casos

**Punto de interés: la visión de conjunto del trabajo de respuesta.** La segunda captura muestra el dashboard, los contadores de casos, tareas y alertas, y el acceso a las áreas de investigación.

[![IRIS: dashboard con indicadores de casos y alertas, menú de investigación y listado de casos](iris-dashboard.png)](iris-dashboard.png)

**Qué destaca en esta captura:**

- **Franja superior:** resumen de casos abiertos, casos asignados, tareas y alertas asignadas.
- **Menú izquierdo:** acceso a casos, alertas, búsquedas y actividades.
- **Parte inferior:** listado de casos, incluido un caso de prueba relacionado con Wazuh. La captura muestra su presencia; no documenta el proceso de configuración de esa integración.

Los números corresponden al momento de la captura, no a estadísticas en tiempo real.

## Objetivo del laboratorio

Practicar cómo registrar una alerta, abrir un caso, organizar tareas de investigación y dejar documentado el seguimiento de un incidente. El objetivo es conectar la detección con una respuesta ordenada y trazable.

## Descargar e instalar IRIS

La aplicación se obtiene del proyecto **DFIR-IRIS**. Este repositorio contiene la presentación y las capturas del laboratorio.

1. Consulta la [guía de inicio oficial](https://docs.dfir-iris.org/latest/getting_started/) y sus requisitos.
2. Descarga el [repositorio oficial iris-web](https://github.com/dfir-iris/iris-web).
3. Selecciona una [versión publicada](https://github.com/dfir-iris/iris-web/releases) y sigue las instrucciones correspondientes a esa versión.
4. Configura tu propio entorno y tus propias credenciales.

La guía oficial utiliza Docker y Docker Compose. Los pasos y requisitos pueden variar entre versiones; la apariencia de estas capturas pertenece al entorno mostrado y puede diferir de versiones posteriores.

No se distribuyen bases de datos, credenciales ni archivos de configuración de mi instalación.

## Recursos

- [DFIR-IRIS · Proyecto oficial](https://github.com/dfir-iris/iris-web)
- [Documentación oficial](https://docs.dfir-iris.org/)
- [Versiones y descargas](https://github.com/dfir-iris/iris-web/releases)
- [💻 Perfil de W4lterSec](https://github.com/W4lterSec)

IRIS es un proyecto de DFIR-IRIS. Este repositorio documenta mi uso de la herramienta en un laboratorio.
