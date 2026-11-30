<div align="center">

![Seguimiento Institucional](assets/portada.svg)

# Dashboard de Seguimiento Institucional

### De hojas de cálculo a información para la toma de decisiones

Seguimiento técnico, territorial y presupuestal de convenios en una interfaz interactiva.

**HTML · CSS · JavaScript · Excel · Análisis local · Uso sin conexión**

[Comenzar](#uso-rápido) · [Funcionalidades](#funcionalidades) · [Publicación](GUIA_PUBLICACION.md) · [Seguridad](SECURITY.md)

**Elaborado por Gabriel Esteban Cardozo**

</div>

## El proyecto

Una herramienta para integrar información dispersa en archivos Excel y facilitar el seguimiento de productos, recursos y contratos. Permite explorar indicadores, identificar saldos y consultar la gestión territorial sin cargar los archivos seleccionados a un servidor.

El caso de uso es el seguimiento del Convenio DAFP–ESAP 357-2026. Esta edición conserva la configuración y las reglas específicas de ese convenio: no es un sistema financiero genérico ni sustituye los registros oficiales.

## Funcionalidades

| Módulo | Qué permite analizar |
| --- | --- |
| Seguimiento técnico | Avance de productos, productos terminados al 100 %, direcciones DAFP/ESAP y cortes históricos. |
| Gestión territorial | Mapa de Colombia con límites departamentales, marcadores y detalle de registros. |
| Ejecución presupuestal | Recursos comprometidos, pagos, saldos, liberaciones, adiciones y ejecución mensual. |
| Contratos | Contratistas por producto, fechas exactas de terminación y estado de vigencia. |
| Exploración | Filtros, selección desde visualizaciones, tablas y conclusiones calculadas. |
| Portabilidad | Exportación CSV y descarga de un HTML interactivo con los archivos cargados incorporados. |
| Continuidad | Recuperación de la última carga en el mismo navegador mediante IndexedDB. |

### Decisiones de diseño

- Fondo azul oscuro y acentos amarillos, naranjas y azules.
- Indicadores y gráficos complementados con tablas de detalle.
- Diferenciación entre productos principales y componentes para evitar inflar el conteo.
- Conservación de varias filas de contratistas para un mismo producto, incluidas cesiones.
- Funcionamiento autónomo: estilos, lógica, cartografía y descompresión están incorporados en `index.html`.

## Uso rápido

1. Descarga el repositorio con **Code → Download ZIP** y descomprímelo.
2. Abre `index.html` en un navegador de escritorio actualizado.
3. Carga o arrastra los Excel de seguimiento técnico y/o ejecución presupuestal.
4. Explora las visualizaciones y aplica los filtros disponibles.
5. Utiliza **Descargar dashboard con datos** si necesitas compartir una copia interactiva de ese corte.

No requiere Node.js, instalación de paquetes ni servidor para esta edición estática. Algunas APIs del navegador pueden tener restricciones al abrir archivos locales; GitHub Pages ofrece un origen HTTPS para el uso publicado.

## Estructura esperada del Excel

### Seguimiento técnico

El lector reconoce las hojas técnicas de Desarrollo Organizacional, Empleo Público, Gestión del Conocimiento, Gestión y Desempeño Institucional, Participación y Transparencia, OTIC y Subdirección; también admite sus abreviaturas configuradas.

Las hojas complementarias son `RESUMEN`, `HISTORICO X ACTIVIDADES` y `Estrategia_ Territorial`, con sus variantes reconocidas por el lector. Deben conservarse los encabezados y relaciones de la plantilla original.

### Seguimiento presupuestal

Se reconocen las hojas `Primer Corte` y `Ejecución Recurso Incorporado`.

Entre los campos utilizados están ID de producto, contratista, direcciones, valor, compromiso, modificaciones, pagos y `FECHA DE TERMINACIÓN`. El archivo puede contener varias filas para un mismo producto. Modificaciones negativas se interpretan como liberaciones y positivas como adiciones.

No se distribuyen Excel reales ni una plantilla de ejemplo en este repositorio. Una demostración pública con datos debe utilizar información sintética o expresamente autorizada.

## Privacidad y forma de compartir

| Acción | Resultado |
| --- | --- |
| Cargar un Excel local | El navegador lo procesa localmente. |
| Cerrar y volver a abrir | Se intenta recuperar la última carga del mismo navegador y origen. No equivale a una copia de seguridad. |
| Compartir la URL de GitHub Pages | Se comparte la aplicación, no los Excel locales de quien envía. |
| Descargar dashboard con datos | Se genera un HTML que contiene los archivos cargados; sus destinatarios pueden acceder a esos datos. |
| Cargar desde OneDrive | Se realizan solicitudes a Microsoft. Depende de permisos, formato del vínculo y restricciones CORS. |

El guardado local no se sincroniza entre equipos. Borrar datos del navegador, usar modo privado o cambiar de dominio puede impedir recuperar la sesión.

La integración OneDrive no implementa inicio de sesión Microsoft ni elimina restricciones de acceso. No publiques vínculos institucionales ni credenciales en el repositorio.

## Publicación en GitHub Pages

Esta carpeta es una exportación estática del dashboard, no el proyecto contenedor Vinext utilizado para su publicación original.

1. Sube los archivos a un repositorio nuevo.
2. Configura **Settings → Pages → Deploy from a branch**.
3. Selecciona la rama `main` y la carpeta `/(root)`.
4. Guarda y consulta la URL indicada por GitHub.

Consulta [la guía completa](GUIA_PUBLICACION.md) para preparar el repositorio, personalizar su presentación y publicar sin exponer datos.

## Alcance y limitaciones

- Las cifras dependen de la calidad, estructura y actualización de los archivos cargados.
- Existen constantes, reglas por producto/dirección, vigencias y totales específicos del convenio. Los totales generales incorporados en el código no cambian al cargar otro Excel. Revisa su pertinencia antes de reutilizarlo.
- La vigencia de los contratos se calcula frente a la fecha del dispositivo; no es un estado contractual certificado por SECOP II.
- La ejecución mensual incluye pagos y una línea de porcentaje **acumulado** sobre la base ajustada.
- La cartografía y los marcadores son una referencia analítica, no georreferenciación de precisión.
- Una URL pública o un HTML con datos incorporados no incorpora control de acceso por sí mismo.
- No se ha incluido una batería automatizada de pruebas en esta exportación. Valida los totales y filtros con tus archivos antes de cada entrega.

## Desarrollo y contribuciones

El código de esta edición está en `index.html`. Puedes editarlo con un editor de texto y recargar el navegador. Las instrucciones y comprobaciones sugeridas están en [CONTRIBUTING.md](CONTRIBUTING.md).

## Créditos y derechos

- Elaboración del dashboard: **Gabriel Esteban Cardozo**.
- Descompresión ZIP/XLSX: **fflate**, incluida bajo licencia MIT; aviso en [third-party/fflate-LICENSE.txt](third-party/fflate-LICENSE.txt).
- Cartografía: adaptación de *Departments of colombia.svg*, atribuida en el código a Camilo Sanchez / Wikimedia Commons. Véase [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Los logos de Función Pública y ESAP conservan los derechos de sus titulares. Su presencia no implica aval oficial de esta publicación.

No se ha asignado una licencia general al código propio. Antes de permitir su reutilización, verifica la titularidad y elige una licencia. La publicación del repositorio no sustituye esa decisión. Los derechos y licencias de los componentes de terceros se mantienen.
