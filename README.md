# La Butaca

Lista de peticiones de Jellyfin preparada para GitHub Pages y Supabase. Funciona como web y como **app instalable (PWA)** en el móvil, compartiendo la misma lista para todo el mundo.

## Publicación gratuita

1. Crea un proyecto en Supabase.
2. En el SQL Editor de Supabase, abre una consulta, pega el contenido de `supabase-setup.sql` y ejecútala.
3. En Authentication, desactiva los nuevos registros. Desde Authentication > Users, crea manualmente el usuario administrador con tu correo y la contraseña elegida.
4. En Settings > API Keys, copia la URL del proyecto y la Publishable key. Ponlas en `config.js` como `supabaseUrl` y `supabaseAnonKey`. La Publishable key se puede publicar porque las políticas de RLS limitan los permisos; nunca uses una Secret key o service_role en este archivo.
5. Sube los archivos de este proyecto a la raíz de un repositorio de GitHub, incluidos `manifest.webmanifest`, `sw.js`, `pwa.css` y la carpeta `icons/`. No subas archivos `.env` ni claves secretas.
6. En el repositorio, abre Settings > Pages; en Build and deployment elige Deploy from a branch, selecciona `main` y la carpeta `/(root)`, y guarda. **GitHub Pages tiene que estar activado** para que la web (y la PWA) se sirvan por HTTPS, requisito para poder instalarla.
7. Cuando Pages termine la publicación, usa la dirección que aparece en esa pantalla. Envía una petición de prueba y comprueba que el nombre solo aparece tras iniciar sesión como administrador.

El formulario público puede crear solicitudes y consultar la tabla de actualizaciones, que no contiene nombres. Solo los usuarios autenticados pueden leer, cambiar o borrar solicitudes. Mantén desactivados los registros públicos de Supabase para que solo el usuario administrador que creaste pueda iniciar sesión.

## Instalar la app en el móvil

Comparte el enlace de GitHub Pages con quien quieras: cualquiera puede abrirlo, enviar peticiones y ver las actualizaciones. La administración sigue requiriendo iniciar sesión.

### Android (Chrome)

1. Abre el enlace en Chrome.
2. Toca **Instalar** en el aviso que aparece en la propia página, o abre el menú ⋮ y elige **Instalar aplicación** / **Añadir a pantalla de inicio**.
3. La Butaca quedará en tu pantalla de inicio y se abrirá a pantalla completa, como una app más.

### iPhone / iPad (Safari)

1. Abre el enlace en Safari (tiene que ser Safari, no otro navegador).
2. Toca el botón **Compartir**.
3. Elige **Añadir a pantalla de inicio** y confirma con **Añadir**.

La app necesita conexión para cargar y enviar peticiones (los datos viven en Supabase y nunca se guardan en el teléfono). Sin conexión solo se muestra la página guardada, sin datos actualizados.
