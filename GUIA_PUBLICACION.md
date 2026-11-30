# Guía de publicación profesional en GitHub

Esta guía corresponde al paquete estático incluido. No modifica el dashboard original publicado ni lo sincroniza automáticamente con GitHub.

## 1. Revisión antes de publicar

- Comprueba que tienes autorización para publicar el código, los logos y las cifras generales incorporadas en él.
- No subas los Excel de operación ni el HTML generado por **Descargar dashboard con datos**.
- El `index.html` incluido tiene vacío el bloque `embeddedWorkbookData`; no lleva Excel incrustados. Sí conserva vigencias, reglas y cifras generales del convenio en el código.
- Revisa también los nombres o cifras que puedan aparecer en capturas. Usa datos sintéticos para una demostración pública.
- No subas `.env`, tokens, URLs privadas de OneDrive ni credenciales.
- `.gitignore` ayuda con Git, pero no evita que adjuntes manualmente información por la web; tampoco elimina archivos ya versionados.

## 2. Crear el repositorio

En GitHub, pulsa **+ → New repository**.

| Campo | Propuesta |
| --- | --- |
| Repository name | `dashboard-seguimiento-institucional` |
| Description | `Dashboard interactivo para el seguimiento técnico, territorial y presupuestal de convenios. Excel local, filtros cruzados y uso offline.` |
| Visibility | Público solo después de la revisión de autorización; privado mientras preparas el contenido. |
| README / .gitignore / License | No generarlos desde el formulario si vas a usar los archivos incluidos. La licencia se decide aparte. |

Pulsa **Create repository**. No necesitas crear un repositorio con el nombre de tu usuario: se trata de un sitio de proyecto.

## 3. Subir el paquete: opción web

1. Descomprime el ZIP.
2. En el repositorio nuevo, usa **uploading an existing file** o **Add file → Upload files**.
3. Arrastra el contenido de la carpeta `dashboard-seguimiento-institucional`, no el ZIP ni la carpeta contenedora completa.
4. Verifica que `index.html` y `README.md` queden en la raíz y que `assets/` y `third-party/` conserven su estructura.
5. Comprueba que se incluyen los archivos `.gitignore` y `.nojekyll`. Windows puede ocultarlos; si hace falta, créalos con **Add file → Create new file**. `.nojekyll` puede contener un salto de línea.
6. Escribe un mensaje como `feat: publicar dashboard institucional estático` y confirma el commit.

La portada del README utiliza `assets/portada.svg`; no necesita un servicio de imágenes externo.

## 4. Alternativa con Git

Abre una terminal dentro de la carpeta descomprimida. Sustituye `TU_USUARIO` por tu usuario de GitHub; no ejecutes esto dentro del checkout del Site original.

```bash
git init
git branch -M main
git add README.md GUIA_PUBLICACION.md CONTRIBUTING.md SECURITY.md CHANGELOG.md THIRD_PARTY_NOTICES.md .gitignore .nojekyll index.html assets third-party
git status
git diff --cached --stat
git commit -m "feat: publicar dashboard institucional estático"
git remote add origin https://github.com/TU_USUARIO/dashboard-seguimiento-institucional.git
git push -u origin main
```

Revisa la lista de archivos antes del commit. Autentícate con GitHub Desktop, Git Credential Manager o GitHub CLI según tu configuración; no pegues tokens en los comandos, archivos o URLs del repositorio.

## 5. Activar GitHub Pages

En el repositorio:

1. Abre **Settings → Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. En **Branch**, selecciona `main`.
4. En la carpeta selecciona `/(root)`.
5. Pulsa **Save**.
6. Consulta el estado en **Actions** y espera a que finalice el despliegue.
7. Vuelve a **Settings → Pages** y abre la URL que indique GitHub; normalmente será `https://TU_USUARIO.github.io/dashboard-seguimiento-institucional/`.

No se necesita compilar ni configurar Node.js para esta edición. `index.html` es el punto de entrada. GitHub Pages es publicación web, no almacenamiento compartido del Excel ni un servidor de autenticación.

En GitHub Free, Pages está disponible para repositorios públicos. Las opciones de repositorios privados dependen del plan y de la organización. No asumas que hacer privado el repositorio protege el sitio publicado.

## 6. Personalizar la presentación

### README

El README incluido ya contiene portada, problema, funcionalidades, tecnologías, instrucciones, límites y créditos. Cuando tengas la URL definitiva, añade bajo el título:

```markdown
[Abrir demo](https://TU_USUARIO.github.io/dashboard-seguimiento-institucional/)
```

No enlaces la URL de edición del repositorio como si fuera la demo.

### About

En la página principal del repositorio, edita **About**:

- **Website:** URL final de GitHub Pages.
- **Topics:** `dashboard`, `data-visualization`, `javascript`, `excel`, `public-sector`, `budget-monitoring`, `offline-first`, `colombia`.

### Vista previa

Si quieres mostrar las gráficas antes de que el visitante cargue un Excel, prepara un Excel ficticio compatible y captura una vista poblada. Añade la imagen en `assets/captura-demo.png` y muéstrala en el README con:

```markdown
![Vista del dashboard con datos ficticios](assets/captura-demo.png)
```

No uses una captura de contratistas reales sin autorización. La portada incluida es ilustrativa y no sustituye una captura funcional.

### Social preview y versión

- En la configuración del repositorio, busca **Social preview** y carga una imagen PNG/JPG preparada para compartir, por ejemplo de 1280 × 640 px. El SVG del README no se utiliza automáticamente como vista previa social.
- Tras validar la primera publicación, crea una **Release** con etiqueta `v1.0.0` y explica que es la primera edición pública estática, no la primera versión histórica del dashboard.
- Si tienes autorización sobre el código y deseas permitir su reutilización, incorpora una licencia adecuada. No apliques automáticamente la licencia a logos, datos o material de terceros.
- Puedes fijar el repositorio en tu perfil con **Customize your pins**.

## 7. Comprobar el resultado

- [ ] La URL publicada abre el dashboard y no devuelve 404.
- [ ] La portada del README y los enlaces se visualizan correctamente.
- [ ] Un Excel de prueba autorizado carga y sus totales coinciden con el origen.
- [ ] Funcionan filtros DAFP/ESAP, productos, tablas y mapa.
- [ ] La descarga CSV responde a la selección.
- [ ] El HTML con datos abre sin conexión y conserva la información de prueba.
- [ ] Al recargar en el mismo navegador se recupera la sesión, si el almacenamiento está permitido.
- [ ] Un navegador limpio no recibe los Excel de otra persona.
- [ ] OneDrive se prueba con un vínculo autorizado; si falla por permisos o CORS, se utiliza carga local.
- [ ] No hay Excel, credenciales, datos personales ni capturas sensibles en el repositorio o en su historial.

## 8. Actualizarlo después

Para actualizar la aplicación, sustituye `index.html`, actualiza el changelog y haz un nuevo commit. Pages publicará los cambios de la rama configurada. Para actualizar solo los datos de tu sesión, carga el nuevo Excel en el dashboard: eso no modifica GitHub ni los datos que verán otras personas.

Los cambios hechos en el Site original no se reflejan automáticamente en este repositorio: exporta de nuevo el HTML base, sin archivos incrustados, y repite las validaciones.

## Documentación oficial

- Crear repositorios: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository
- Subir archivos: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- Configurar Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Licencias: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository
