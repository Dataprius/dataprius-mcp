# Dataprius MCP

> Accede a tus carpetas y archivos de Dataprius: busca, lee, sube y organiza documentos de tu empresa desde la conversación.

**URL del servidor:** `https://mcp.dataprius.com/mcp` (servidor MCP remoto)
**Autenticación:** OAuth 2.1, con tus API keys de Dataprius (Client Id y Secret Key)

English version: [README.md](README.md)

Dataprius es un almacenamiento de archivos en la nube para empresas. Este conector permite que el asistente trabaje con los archivos de tu cuenta de Dataprius en tu nombre: explorar la estructura de carpetas, buscar archivos y carpetas por nombre, leer el contenido de documentos de texto e imágenes, subir archivos nuevos (de cualquier tamaño, hasta 2 GB) y mantener todo ordenado creando, renombrando, moviendo o eliminando carpetas y archivos. Los administradores de la cuenta también pueden gestionar los usuarios web y las carpetas a las que accede cada uno.

Las operaciones de eliminación están marcadas como destructivas, así que el asistente pide confirmación antes de borrar nada. Al subir un archivo con el mismo nombre que uno existente, Dataprius conserva una copia de seguridad de la versión anterior. Lo que se elimina va a la papelera de Dataprius; no se borra de forma permanente.

## Funciones

- **Explorar:** ver el contenido completo de una carpeta (subcarpetas y archivos) por ID o por ruta.
- **Leer:** descargar archivos de texto (txt, csv, json, md, código…) e imágenes para que el asistente los lea o los resuma.
- **Buscar:** encontrar archivos y carpetas por nombre o etiqueta, en toda la cuenta o dentro de una carpeta.
- **Subir:** crear archivos nuevos en cualquier carpeta, creando la ruta si no existe.
- **Archivos grandes:** subir y descargar archivos de hasta 2 GB mediante un enlace temporal, sin que el archivo pase por la conversación (ver [Archivos grandes](#archivos-grandes-hasta-2-gb)).
- **Organizar:** crear, renombrar, mover y eliminar carpetas y archivos.
- **Usuarios y permisos:** listar, crear, editar, eliminar e invitar a los usuarios web de la cuenta, y permitir o prohibir carpetas a cada uno.

## Cómo conectarlo

1. Añade Dataprius:
   - **Claude:** abre el [conector Dataprius](https://claude.ai/directory/dataprius) en el directorio de conectores y añádelo. También puedes añadirlo como conector personalizado con la URL `https://mcp.dataprius.com/mcp` (**Plugins** → **Añadir conector personalizado**).
   - **ChatGPT:** abre el [plugin Dataprius](https://chatgpt.com/plugins/plugin_asdk_app_6b104de8b2b08191a226eb2209187eb2) en el directorio de plugins y añádelo.
2. Se abrirá la página de Dataprius: introduce el Client Id y la Secret Key de tu cuenta y pulsa **Autorizar**.
3. Vuelves a la conversación con el conector activo.

En otros clientes MCP, añade un servidor remoto con la URL `https://mcp.dataprius.com/mcp`; el cliente inicia el flujo OAuth.

### Mistral (Le Chat)

Mistral no detecta sola la forma de iniciar sesión, así que añade Dataprius como conector personalizado y rellena una vez los ajustes de OAuth. Hazlo desde la consola de Mistral Studio, en [console.mistral.ai/connectors](https://console.mistral.ai/connectors): en nuestras pruebas, la opción OAuth aparece deshabilitada en `chat.mistral.ai/connections` y no se puede seleccionar allí.

1. Abre [console.mistral.ai/connectors](https://console.mistral.ai/connectors) (**Conectores**) y pulsa **Nuevo conector** → **Añadir conector personalizado**. En **Protocolo** deja **MCP**, en **Servidor** pon `https://mcp.dataprius.com/mcp` y en **Título** pon `Dataprius`.
2. En **Autenticación**, en **Método de autenticación**, elige **OAuth2.1** y activa **Configuración avanzada de OAuth**.
3. Pulsa **Importar**, pega el JSON de abajo y confirma. Rellena las URL del emisor, de autorización, de token y de registro. Después, en **Flujo de OAuth**, comprueba que está seleccionada la opción de registro dinámico (*Authorization Code - Dynamic Registration (DCR)*) y **no** la que viene por defecto, *Código de autorización - Credenciales personalizadas*, que pide un ID de cliente.
4. Escribe en **Resource URL** (URL del recurso) `https://mcp.dataprius.com/mcp` y comprueba que **Support PKCE (S256)** está activado.
5. Pulsa **Crear y conectar**, introduce tu Client Id y Secret Key en la página de Dataprius y pulsa **Autorizar**.

```json
{
  "issuer": "https://mcp.dataprius.com/",
  "authorization_endpoint": "https://mcp.dataprius.com/authorize",
  "response_types_supported": ["code"],
  "code_challenge_methods_supported": ["S256"],
  "token_endpoint": "https://mcp.dataprius.com/token",
  "token_endpoint_auth_methods_supported": ["client_secret_post", "none"],
  "grant_types_supported": ["authorization_code", "refresh_token"],
  "scopes_supported": ["dataprius"],
  "revocation_endpoint": "https://mcp.dataprius.com/revoke",
  "revocation_endpoint_auth_methods_supported": ["client_secret_post"],
  "registration_endpoint": "https://mcp.dataprius.com/register"
}
```

## Autenticación

OAuth 2.1. Necesitas una cuenta de Dataprius y sus API keys (Client Id y Secret Key), que se obtienen en Dataprius Desktop. Más información en [Obtener API Keys](https://dataprius.com/api-desarrolladores.html).

## Herramientas

El servidor expone 26 herramientas. Las de solo lectura nunca modifican nada de tu cuenta.

| Herramienta | Qué hace | Solo lectura | Destructiva |
|---|---|---|---|
| `browse_folder` | Contenido completo de una carpeta (info, subcarpetas y archivos) | Sí | No |
| `list_folders` | Subcarpetas de una carpeta, paginado | Sí | No |
| `list_files` | Archivos de una carpeta, paginado | Sí | No |
| `get_folder_info` | Datos de una carpeta | Sí | No |
| `find_folder_by_path` | Ruta → ID de carpeta | Sí | No |
| `search` | Busca archivos y carpetas por nombre o etiqueta (hasta 500 resultados) | Sí | No |
| `get_file_info` | Datos de un archivo | Sí | No |
| `download_file` | Contenido de un archivo pequeño (texto, imagen o base64). Si es grande, devuelve un enlace de descarga temporal | Sí | No |
| `create_download_link` | Enlace temporal para descargar un archivo de cualquier tamaño | Sí | No |
| `create_folder` | Crea una subcarpeta | No | No |
| `create_folder_path` | Crea una ruta completa | No | No |
| `rename_folder` | Renombra una carpeta | No | No |
| `rename_file` | Renombra un archivo | No | No |
| `move_folder` | Mueve una carpeta (con su contenido) a otra carpeta o a la raíz; si hay una con el mismo nombre, se fusionan | No | Sí |
| `move_file` | Mueve un archivo a otra carpeta (no a la raíz) | No | No |
| `upload_file` | Sube un archivo pequeño escrito en la propia llamada (sobrescribe si existe; se conserva copia de la versión anterior) | No | Sí |
| `create_upload_link` | Enlace temporal para subir archivos de hasta 2 GB a una carpeta (sobrescribe los del mismo nombre; se conserva copia de la versión anterior) | No | Sí |
| `delete_folder` | Borra una carpeta y su contenido | No | Sí |
| `delete_file` | Borra un archivo | No | Sí |
| `list_users` | Usuarios web de la cuenta, paginado | Sí | No |
| `get_user` | Datos de un usuario web | Sí | No |
| `create_user` | Crea un usuario web (no envía correo) | No | No |
| `update_user` | Modifica un usuario web; esta herramienta nunca cambia la contraseña | No | Sí |
| `delete_user` | Borra un usuario web | No | Sí |
| `invite_user` | Envía por correo una invitación con un código de un solo uso; el usuario elige después su propia contraseña | No | No |
| `set_folder_permission` | Permite o prohíbe a un usuario web una carpeta y sus subcarpetas | No | Sí |

Las herramientas de usuarios trabajan sobre los usuarios web de la cuenta y requieren una cuenta con permiso para gestionarlos.

Carpetas y archivos se identifican con IDs cortos (p. ej. `X3lXnB`); la carpeta raíz es `0`. Las rutas son relativas a la raíz, p. ej. `Administracion/Facturas`.

## Archivos grandes (hasta 2 GB)

Los archivos solo viajan por la conversación cuando son pequeños. Para todo lo demás, y para PDF, imágenes, vídeos o zips, el asistente usa un **enlace temporal** y el archivo no pasa por el chat:

- **Subir:** el asistente llama a `create_upload_link` y te da un enlace. Ábrelo en cualquier navegador (ordenador, tableta o móvil) y suelta el archivo; con el mismo enlace se pueden enviar varios. Si el asistente puede ejecutar comandos, también puede subirlo él con `curl -T archivo <enlace>`.
- **Descargar:** el asistente llama a `create_download_link` (o a `download_file`, que devuelve el enlace automáticamente si el archivo es grande) y te da un enlace que abres en el navegador o descargas con `curl`.

Cada enlace vale unos minutos (15 para subidas y 30 para descargas), está ligado a tu cuenta y a una sola carpeta o archivo, y no sirve para nada más. El archivo se transmite directamente entre tu dispositivo y Dataprius; el servidor no guarda copia.

## Ejemplos de uso

1. «¿Qué hay en mi carpeta Clientes?» — El asistente muestra sus subcarpetas y archivos.
2. «Lee el archivo Presupuesto 2026.csv de la carpeta Proyectos y dime el total por departamento.» — Busca la carpeta, descarga el archivo y calcula los totales.
3. «Crea la carpeta Clientes/ACME/2027 y guarda en ella un archivo acta-reunion.md con el resumen de esta conversación.» — Crea la ruta completa y sube el archivo.
4. «Renombra informe.txt de la carpeta Ventas a informe-final.txt.» — Localiza el archivo y lo renombra.
5. «Mueve informe-final.txt de Ventas a la carpeta Archivo.» — Localiza las dos carpetas y mueve el archivo.
6. «Quiero subir un vídeo de 500 MB a Marketing/Videos.» — Te da un enlace; lo abres, sueltas el vídeo y queda en esa carpeta.
7. «Busca todos los archivos con "factura" en el nombre y dime en qué carpetas están.» — Busca en la cuenta y los lista por carpeta.

## Privacidad

El Client Id y la Secret Key se guardan cifrados (AES-256-GCM) y solo se usan para llamar a la API de Dataprius en nombre del usuario. Los tokens de acceso se guardan únicamente como hash. El servidor no almacena el contenido de los archivos: solo lo transmite entre Dataprius y el asistente o, en los archivos grandes, entre tu dispositivo y Dataprius mediante un enlace temporal. Esos enlaces son aleatorios, caducan en minutos, se guardan en memoria solo como hash y se pierden al reiniciar el servidor. Las conexiones caducan a los 30 días sin uso y los datos de un usuario sin conexiones se eliminan a los 90 días.

Política de privacidad: [Aviso legal y política de privacidad de Dataprius](https://dataprius.com/aviso-legal-politica-privacidad.html)

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| La página de autorización rechaza las claves | Revisa Client Id y Secret Key; solicita unas nuevas si hace falta. |
| El conector deja de funcionar pasado un tiempo | La conexión puede haber caducado (30 días sin uso). Quítalo y vuelve a añadirlo. |
| «Too many requests» (429) | La API de Dataprius limita las peticiones por IP; espera unos minutos y reintenta. |
| No se encuentra una carpeta o archivo | Usa `browse_folder` desde la raíz (`0`) y navega con los IDs devueltos. |
| Un enlace de subida o descarga dice que no es válido o que ha caducado | Los enlaces duran unos minutos y algunos son de un solo uso. Pide uno nuevo al asistente. |

## También disponible en

- [Directorio de conectores de Claude](https://claude.ai/directory/dataprius)
- [Directorio de plugins de ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b104de8b2b08191a226eb2209187eb2)
- [Registro oficial de MCP](https://registry.modelcontextprotocol.io/?q=dataprius): `com.dataprius/mcp`
- [Glama](https://glama.ai/mcp/connectors/com.dataprius/mcp) · [MCP.so](https://mcp.so/servers/dataprius-7157df) · [LobeHub](https://lobehub.com/mcp/dataprius)

## Relacionado

- [Documentación de la API REST v2](https://github.com/Dataprius/dataprius-api-docs) · [Especificación OpenAPI](https://api.v2.dataprius.com/openapi.json)
- [Documentación interactiva (Postman)](https://api.dataprius.org)
- [Web de Dataprius](https://dataprius.com)

## Soporte

[Contacto](https://dataprius.com/contacto.html) · https://dataprius.com
