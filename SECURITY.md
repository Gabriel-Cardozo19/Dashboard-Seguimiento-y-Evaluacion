# Seguridad y tratamiento de datos

La versión base procesa los archivos locales en el navegador. El guardado de sesión usa IndexedDB y puede ser accesible a otras personas que utilicen el mismo perfil del navegador.

## Precauciones

- No publiques Excel reales ni HTML descargados con datos incrustados.
- Un enlace de GitHub Pages no concede acceso a tus archivos locales.
- El HTML con datos incorpora los Excel y debe tratarse como información compartida, no como una imagen o un informe protegido.
- OneDrive requiere acceso de red y permisos adecuados; no está implementado un flujo de inicio de sesión Microsoft.
- Las reglas y cifras agregadas fijadas en el código también deben revisarse antes de publicar.
- Evita cargar archivos no confiables. Valida los resultados frente a la fuente oficial.

## Reportar un problema sensible

No publiques vulnerabilidades con datos reales, credenciales o información de terceros en un issue abierto. Usa un canal privado acordado con el responsable. Si el repositorio habilita el reporte privado de vulnerabilidades de GitHub, utiliza esa opción. No se publica una dirección de contacto no verificada.

Esta documentación no implica que se haya realizado una auditoría de seguridad integral.
