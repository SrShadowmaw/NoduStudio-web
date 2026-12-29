# NoduStudio Web

**Versión publicada: NoduStudio 1.1.6 Beta** (29 de diciembre de 2026).

Aplicación: https://srshadowmaw.github.io/NoduStudio-web/

Este repositorio contiene los archivos estáticos que sirven GitHub Pages. El
código fuente completo y las pruebas se mantienen en el repositorio privado
`NoduStudio-privado`; los archivos de la app entregados al navegador son
públicos e inspeccionables.

## Novedades de 1.1.5 Beta

- Asistente opcional para OpenAI, Claude y Gemini con la clave API y el modelo
  elegidos por cada usuario; las solicitudes van directamente al proveedor.
- La clave no se guarda ni se envía a servidores de NoduStudio. Permanece en
  memoria de esta pestaña; el código de la app puede acceder a ella mientras se
  usa, así que se recomienda una clave restringida.
- El historial conversacional se mantiene solo en memoria de la pestaña. La API
  puede facturarse por separado de las suscripciones web.
- El archivo actual del IDE solo se adjunta si el usuario lo marca. Incluye
  acceso al asistente desde Inicio y desde la barra de herramientas del editor.
- Interfaz traducida a los siete idiomas y accesible en móvil.

Algunos proveedores pueden bloquear solicitudes directas desde el navegador
por sus políticas CORS. El asistente está sujeto a la disponibilidad del API,
permisos de la clave y tarifas del proveedor.

## Novedades de 1.1.6 Beta

- Planificador con hoja de ruta de hitos, colores y estado completado; changelog
  para novedades, mejoras y correcciones; y timeline que reúne hitos y plazos
  de proyecto.
- Apartado de documentación y notas con exportación a Markdown, más creador de
  presentaciones de pitch con diapositivas y exportación mediante «Guardar como
  PDF» del navegador.
- Los datos del planificador se guardan localmente en el dispositivo y no se
  sincronizan con Firestore. Todas las secciones y formularios nuevos están
  traducidos a los siete idiomas.

## Novedades de 1.1.4 Beta

- Transiciones más suaves al cambiar de sección y entre vistas del acceso.
- Login con número de versión y cambios de la entrega en un panel plegable.
- Al iniciar sesión, preparación animada del entorno durante 5,5 segundos con
  progreso y pasos visuales; no se retrasa el modo sin cuenta ni los errores.
- Textos nuevos traducidos a los siete idiomas; se respetan las preferencias de
  movimiento reducido.

## Novedades de 1.1.3 Beta

- Inicio renovado para continuar desde el archivo reciente o crear, importar y
  abrir proyectos con accesos directos.
- Los archivos internos `.nodustudio.json` no se muestran como documentos
  recientes.
- Acceso adaptable a móvil y escritorio, conservando Google, correo, registro,
  recuperación de contraseña y modo sin cuenta.
- Compatibilidad visual con los temas y preferencias de interfaz existentes.

La versión visible se define en `main.js` (`VERSION`) y las notas que aparecen
en Inicio y en el login usan los cambios de versión definidos en el código.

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
