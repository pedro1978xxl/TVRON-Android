TVRON para Android — proyecto fuente con compilación en la nube

Este proyecto abre https://tvron.me/ en una aplicación Android a pantalla completa.
No contiene canales ni emisiones; depende de la web y de sus permisos.

CÓMO OBTENER EL APK USANDO SOLO EL MÓVIL
1. Descarga y descomprime este ZIP (usa una app de archivos que permita extraer ZIP).
2. Crea una cuenta gratuita en GitHub desde el navegador del móvil e inicia sesión.
3. Crea un repositorio nuevo, por ejemplo "tvron-android".
4. Sube el CONTENIDO de esta carpeta al repositorio, conservando las carpetas y el archivo
   oculto .github/workflows/build-apk.yml.
5. En GitHub, abre la pestaña Actions del repositorio.
6. Selecciona "Build TVRON APK" y pulsa "Run workflow".
7. Cuando termine correctamente, abre la ejecución y descarga el artefacto "TVRON-APK".
8. Extrae el ZIP descargado; dentro estará app-debug.apk. Tócalo para instalarlo.
   Si Android lo solicita, permite instalar aplicaciones desde el navegador/gestor de archivos.

NOTAS
- La compilación se realiza en los servidores de GitHub, no en tu móvil.
- El APK generado es de depuración y no está firmado para publicación en Play Store.
- La reproducción depende de la compatibilidad de tvron.me con Android WebView.
- El icono y la identidad gráfica pueden personalizarse en una siguiente versión.
