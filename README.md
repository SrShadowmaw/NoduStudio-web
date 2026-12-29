# NoduStudio Web

**Versión publicada: NoduStudio 1.1.3 Beta** (29 de diciembre de 2026).

Aplicación: https://srshadowmaw.github.io/NoduStudio-web/

Este repositorio contiene los archivos estáticos que sirven GitHub Pages. El
código fuente completo y las pruebas se mantienen en el repositorio privado
`NoduStudio-privado`; los archivos de la app entregados al navegador son
públicos e inspeccionables.

## Novedades de 1.1.3 Beta

- Inicio renovado para continuar desde el archivo reciente o crear, importar y
  abrir proyectos con accesos directos.
- Los archivos internos `.nodustudio.json` no se muestran como documentos
  recientes.
- Acceso adaptable a móvil y escritorio, conservando Google, correo, registro,
  recuperación de contraseña y modo sin cuenta.
- Compatibilidad visual con los temas y preferencias de interfaz existentes.

La versión visible se define en `main.js` (`VERSION`) y las notas que aparecen
en Inicio en `interfaz/ui.js` (`TABLERO_VERSION`).

## Publicación

1. En **Settings → Pages**, selecciona **GitHub Actions** como fuente de publicación.
2. Sincroniza desde `NoduStudio-privado` los archivos estáticos necesarios para
   la versión; no copies herramientas o archivos privados que no pertenezcan al
   sitio desplegado.
3. Actualiza el número en `main.js`, las notas en `interfaz/ui.js` y este
   README. Revisa cambios y publica en `main`.
4. Inicia **Actions → Deploy NoduStudio → Run workflow** y espera a que el
   workflow termine correctamente.
5. Comprueba el sitio publicado en móvil y escritorio y confirma que el número
   visible corresponde a la entrega.

## Pruebas y descarga

Las pruebas automatizadas y la auditoría pertenecen al repositorio privado;
consulta `herramientas/pruebas/LEEME.md` allí para los comandos y su alcance.
El ZIP completo de una entrega se genera desde el repositorio fuente, con todos
los archivos del proyecto y sin `.git/`; verifica el archivo antes de
compartirlo.
