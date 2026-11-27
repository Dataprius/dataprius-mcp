# Dataprius MCP

> Conecta Claude (y otros asistentes de IA compatibles con MCP) a tus archivos de [Dataprius](https://dataprius.com): explora carpetas, lee documentos, sube archivos y mantén todo ordenado desde la conversación.

**URL del servidor:** `https://mcp.dataprius.com/mcp` (servidor MCP remoto, Streamable HTTP)
**Autenticación:** OAuth 2.1, con tus API keys de Dataprius (Client Id y Secret Key)

English version: [README.md](README.md)

## Qué puedes hacer

- **Explorar:** ver el contenido completo de una carpeta (subcarpetas y archivos), por ID o por ruta.
- **Leer:** descargar archivos de texto (txt, csv, json, md, código…) e imágenes para que el asistente los lea o los resuma.
- **Subir:** crear archivos nuevos en cualquier carpeta, creando la ruta si no existe.
- **Organizar:** crear, renombrar y eliminar carpetas y archivos.

## Requisitos

Una cuenta de Dataprius y sus API keys (Client Id y Secret Key). Cualquier usuario de la cuenta (administrador o compañero) puede solicitarlas desde la aplicación Dataprius. Más información en [Obtener API Keys](https://dataprius.com/api-desarrolladores.html).

## Conectarlo a Claude

1. En Claude, abre **Plugins** (Conectores) y elige **Añadir conector personalizado**.
2. Introduce la URL del servidor: `https://mcp.dataprius.com/mcp`
3. Se abre una página de Dataprius: introduce tu **Client Id** y tu **Secret Key** y pulsa **Autorizar**.
4. Vuelves a la conversación con el conector activo.

En otros clientes MCP, añade un servidor remoto con la misma URL; el cliente iniciará el flujo OAuth.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `browse_folder` | Muestra subcarpetas y archivos de una carpeta (raíz o por ruta). Mejor punto de partida. |
| `list_folders` | Lista las subcarpetas de una carpeta. |
| `list_files` | Lista los archivos de una carpeta. |
| `find_folder_by_path` | Encuentra una carpeta por su ruta, p. ej. `Administracion/Facturas`. |
| `get_folder_info` | Detalles de una carpeta. |
| `get_file_info` | Detalles de un archivo. |
| `download_file` | Lee un archivo: texto o imagen. |
| `upload_file` | Sube un archivo a una carpeta. Sobrescribe si existe el mismo nombre; Dataprius guarda copia de la versión anterior. |
| `create_folder` | Crea una carpeta dentro de otra. |
| `create_folder_path` | Crea una ruta completa, p. ej. `Clientes/ACME/2027`. |
| `rename_folder` | Renombra una carpeta. |
| `rename_file` | Renombra un archivo. |
| `delete_folder` | Elimina una carpeta (va a la papelera de Dataprius). Destructiva. |
| `delete_file` | Elimina un archivo (va a la papelera). Destructiva. |

Carpetas y archivos se identifican con IDs cortos (p. ej. `X3lXnB`); la carpeta raíz es `0`. Las rutas son relativas a la raíz y coinciden con el campo `Path` de las herramientas de listado.

## Seguridad

- Las operaciones de eliminación están marcadas como destructivas: el asistente pide confirmación antes de borrar.
- Lo eliminado va a la papelera de Dataprius; no se borra de forma permanente.
- Al subir un archivo con un nombre existente, se conserva copia de la versión anterior.

## Ejemplos de uso

- «¿Qué hay en mi carpeta Clientes?»
- «Lee el archivo Presupuesto 2026.csv de la carpeta Proyectos y dime el total por departamento.»
- «Crea la carpeta Clientes/ACME/2027 y guarda en ella un archivo acta-reunion.md con el resumen de esta conversación.»
- «Renombra informe.txt de la carpeta Ventas a informe-final.txt.»

## Privacidad

- El Client Id y la Secret Key se guardan cifrados (AES-256-GCM) y solo se usan para llamar a la API de Dataprius en nombre del usuario.
- Los tokens de acceso se guardan únicamente como hash.
- El servidor no almacena el contenido de los archivos: solo lo transmite entre Dataprius y el asistente.
- Las conexiones caducan a los 30 días sin uso y los datos de un usuario sin conexiones se eliminan a los 90 días.
- Política de privacidad: https://dataprius.com/aviso-legal-politica-privacidad.html

## Solución de problemas

| Problema | Qué hacer |
|---|---|
| La página de autorización rechaza las claves | Revisa Client Id y Secret Key; solicita unas nuevas si hace falta. |
| El conector deja de funcionar pasado un tiempo | La conexión puede haber caducado (30 días sin uso). Quítalo y vuelve a añadirlo. |
| «Too many requests» (429) | La API de Dataprius limita las peticiones por IP; espera unos minutos y reintenta. |
| No se encuentra una carpeta o archivo | Usa `browse_folder` desde la raíz (`0`) y navega con los IDs devueltos. |

## Relacionado

- [Documentación de la API REST v2](https://github.com/Dataprius/dataprius-api-docs) · [Especificación OpenAPI](https://api.v2.dataprius.com/openapi.json)
- [Documentación interactiva (Postman)](https://api.dataprius.org)
- [Web de Dataprius](https://dataprius.com)

## Soporte

https://dataprius.com/contacto.html · https://dataprius.com
