# Dataprius MCP

> Accede a tus carpetas y archivos de Dataprius: busca, lee, sube y organiza documentos de tu empresa, y gestiona los usuarios web y su acceso a carpetas, desde la conversación.

**URL del servidor:** `https://mcp.dataprius.com/mcp` (servidor MCP remoto)
**Autenticación:** OAuth 2.1, con tus API keys de Dataprius (Client Id y Secret Key)

English version: [README.md](README.md)

Dataprius es un almacenamiento de archivos en la nube para empresas. Este conector permite que el asistente trabaje con los archivos de tu cuenta de Dataprius en tu nombre: explorar la estructura de carpetas, buscar por nombre o etiqueta, encontrar una carpeta por su ruta, leer el contenido de documentos de texto e imágenes, subir archivos nuevos y mantener todo ordenado creando, renombrando, moviendo o eliminando carpetas y archivos. También puede gestionar los usuarios web de la cuenta (los usuarios externos que reciben acceso a carpetas) y las carpetas a las que accede cada uno.

Las operaciones de eliminación, y las acciones que modifican un usuario web o las carpetas a las que accede, están marcadas como destructivas, así que el asistente pide confirmación antes de ejecutarlas. Invitar a un usuario web envía un correo electrónico real. Al subir un archivo con el mismo nombre que uno existente, Dataprius conserva una copia de seguridad de la versión anterior. Lo que se elimina va a la papelera de Dataprius; no se borra de forma permanente.

## Funciones

- **Explorar:** ver el contenido completo de una carpeta (subcarpetas y archivos) por ID o por ruta.
- **Leer:** descargar archivos de texto (txt, csv, json, md, código…) e imágenes para que el asistente los lea o los resuma.
- **Buscar:** encontrar carpetas y archivos por nombre o por etiquetas de archivo, en toda la cuenta o dentro de una carpeta (hasta 500 resultados).
- **Subir:** crear archivos nuevos en cualquier carpeta, creando la ruta si no existe.
- **Organizar:** crear, renombrar, mover y eliminar carpetas y archivos.
- **Usuarios web y permisos:** listar, crear, modificar y eliminar usuarios web, enviarles un correo de invitación y permitir o prohibir a cada uno una carpeta (y sus subcarpetas).

## Cómo conectarlo

Dataprius es un servidor MCP remoto. Cualquier cliente MCP que admita servidores remotos con OAuth puede usarlo con esta URL: `https://mcp.dataprius.com/mcp`. Al conectar, se abre la página de autorización de Dataprius, que pide tu Client Id y tu Secret Key (ver [Autenticación](#autenticación)).

### Claude

El conector está disponible en el [directorio de conectores de Claude](https://claude.ai/directory/dataprius).

1. Abre el [conector de Dataprius](https://claude.ai/directory/dataprius) y añádelo. O añádelo como conector personalizado con la URL `https://mcp.dataprius.com/mcp` (en Claude: **Plugins** → **Añadir conector personalizado**).
2. Se abrirá la página de Dataprius: introduce el Client Id y la Secret Key de tu cuenta y pulsa **Autorizar**.
3. Vuelves a la conversación con el conector activo.

### Otros clientes MCP

Añade un servidor remoto con la URL `https://mcp.dataprius.com/mcp`; el cliente inicia el flujo OAuth y se abre la página de autorización de Dataprius.

## Autenticación

OAuth 2.1. Necesitas una cuenta de Dataprius y sus API keys (Client Id y Secret Key), que se obtienen en Dataprius Desktop. Más información en [Obtener API Keys](https://dataprius.com/api-desarrolladores.html).

## Herramientas

El servidor expone 24 herramientas. Las de solo lectura nunca modifican nada de tu cuenta.

| Herramienta | Qué hace | Solo lectura | Destructiva |
|---|---|---|---|
| `browse_folder` | Contenido completo de una carpeta (info, subcarpetas y archivos) | Sí | No |
| `list_folders` | Subcarpetas de una carpeta, paginado | Sí | No |
| `list_files` | Archivos de una carpeta, paginado | Sí | No |
| `get_folder_info` | Datos de una carpeta | Sí | No |
| `find_folder_by_path` | Ruta → ID de carpeta | Sí | No |
| `search` | Busca carpetas y archivos por nombre o etiquetas, en la cuenta o dentro de una carpeta (máx. 500 resultados; una búsqueda a la vez) | Sí | No |
| `get_file_info` | Datos de un archivo | Sí | No |
| `download_file` | Contenido de un archivo (texto, imagen o base64) | Sí | No |
| `create_folder` | Crea una subcarpeta | No | No |
| `create_folder_path` | Crea una ruta completa | No | No |
| `rename_folder` | Renombra una carpeta | No | No |
| `rename_file` | Renombra un archivo | No | No |
| `move_folder` | Mueve una carpeta (con su contenido) a otra carpeta o a la raíz; si hay una con el mismo nombre, se fusionan | No | Sí |
| `move_file` | Mueve un archivo a otra carpeta (no a la raíz) | No | No |
| `upload_file` | Sube un archivo (sobrescribe si existe; se conserva copia de la versión anterior) | No | Sí |
| `delete_folder` | Borra una carpeta y su contenido | No | Sí |
| `delete_file` | Borra un archivo | No | Sí |
| `list_users` | Lista los usuarios web de la cuenta, paginado | Sí | No |
| `get_user` | Datos de un usuario web | Sí | No |
| `create_user` | Crea un usuario web (no envía ningún correo) | No | No |
| `update_user` | Modifica un usuario web; la API exige contraseña y esta herramienta la establece | No | Sí |
| `delete_user` | Borra un usuario web | No | Sí |
| `invite_user` | Envía un correo de invitación a un usuario web | No | No |
| `set_folder_permission` | Permite o prohíbe a un usuario web una carpeta y sus subcarpetas | No | Sí |

Carpetas y archivos se identifican con IDs cortos (p. ej. `X3lXnB`); la carpeta raíz es `0`. Las rutas son relativas a la raíz, p. ej. `Administracion/Facturas`.

## Ejemplos de uso

1. «¿Qué hay en mi carpeta Clientes?» — El asistente muestra sus subcarpetas y archivos.
2. «Lee el archivo Presupuesto 2026.csv de la carpeta Proyectos y dime el total por departamento.» — Busca la carpeta, descarga el archivo y calcula los totales.
3. «Crea la carpeta Clientes/ACME/2027 y guarda en ella un archivo acta-reunion.md con el resumen de esta conversación.» — Crea la ruta completa y sube el archivo.
4. «Renombra informe.txt de la carpeta Ventas a informe-final.txt.» — Localiza el archivo y lo renombra.
5. «Mueve informe-final.txt de Ventas a la carpeta Archivo.» — Localiza las dos carpetas y mueve el archivo.
6. «Busca todos los archivos con "factura" en el nombre.» — Hace una búsqueda y lista los archivos con su carpeta.
7. «Da acceso a maria@ejemplo.com a la carpeta Clientes/ACME.» — Localiza el usuario y la carpeta y concede el permiso.

## Privacidad

El Client Id y la Secret Key se guardan cifrados (AES-256-GCM) y solo se usan para llamar a la API de Dataprius en nombre del usuario. Los tokens de acceso se guardan únicamente como hash. El servidor no almacena el contenido de los archivos ni los datos de los usuarios web: solo los transmite entre Dataprius y el asistente. Las conexiones caducan a los 30 días sin uso y los datos de un usuario sin conexiones se eliminan a los 90 días.

Política de privacidad: [Aviso legal y política de privacidad de Dataprius](https://dataprius.com/aviso-legal-politica-privacidad.html)

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| La página de autorización rechaza las claves | Revisa Client Id y Secret Key; solicita unas nuevas si hace falta. |
| El conector deja de funcionar pasado un tiempo | La conexión puede haber caducado (30 días sin uso). Quítalo y vuelve a añadirlo. |
| «Too many requests» (429) | La API de Dataprius limita las peticiones por IP; espera unos minutos y reintenta. |
| «Search in progress» (429 `SEARCH_BUSY`) | Las búsquedas no se pueden hacer en paralelo. Espera unos segundos y repite la búsqueda; envíalas de una en una. |
| No se encuentra una carpeta o archivo | Usa `browse_folder` desde la raíz (`0`) y navega con los IDs devueltos. |

## Relacionado

- [Documentación de la API REST v2](https://github.com/Dataprius/dataprius-api-docs) · [Especificación OpenAPI](https://api.v2.dataprius.com/openapi.json)
- [Documentación interactiva (Postman)](https://api.dataprius.org)
- [Web de Dataprius](https://dataprius.com)

## Soporte

[Contacto](https://dataprius.com/contacto.html) · https://dataprius.com
