# Guía de instalación

## 1. Prepara la hoja de Google Sheets

1. Crea una hoja nueva en Google Sheets y nombra la pestaña `pacientes`.
2. Importa `plantilla/pacientes.csv` (Archivo → Importar) o copia sus columnas:

| Columna | Qué va | Ejemplo |
|---|---|---|
| `id` | Número único por fila | 1 |
| `mascota` | Nombre de la mascota | Firulais |
| `especie` | perro, gato, etc. | perro |
| `dueno` | Nombre del dueño | María |
| `telefono` | Código de país + número, sin `+` ni espacios | 59170000001 |
| `tipo` | Qué le toca | vacuna antirrábica |
| `proxima_fecha` | Fecha en formato AAAA-MM-DD | 2026-12-10 |
| `ultimo_aviso` | Déjala vacía: el flujo la llena | |

3. Borra las filas de ejemplo cuando cargues tus pacientes reales.

## 2. Prepara WhatsApp Business (Cloud API)

1. Crea una app en [Meta for Developers](https://developers.facebook.com) y agrega el producto WhatsApp.
2. Anota el **Phone Number ID** y genera un **token de acceso permanente** (usuario del sistema).
3. Crea y envía a aprobación la plantilla de mensaje descrita en [plantillas-whatsapp.md](plantillas-whatsapp.md).

## 3. Importa el flujo en n8n

1. En n8n: **Workflows → Import from File** y elige `workflows/recordatorios-vacunas.json`.
2. Nodo **Leer pacientes** y nodo **Marcar enviado**: conecta tu credencial de Google Sheets y pega el enlace de tu hoja donde dice `REEMPLAZAR_CON_URL_DE_TU_HOJA`.
3. Nodo **Enviar WhatsApp**:
   - Reemplaza `REEMPLAZAR_PHONE_NUMBER_ID` en la URL por tu Phone Number ID.
   - Crea una credencial **Header Auth** con nombre `Authorization` y valor `Bearer TU_TOKEN`.
4. Nodo **Filtrar próximos**: cambia `DIAS_ANTES` si quieres avisar con más o menos anticipación (por defecto 3 días).
5. Prueba con **Execute Workflow** usando tu propio número en una fila de prueba.
6. Activa el flujo.

## Zona horaria

El flujo está configurado para `America/La_Paz`. Cámbiala en **Workflow Settings → Timezone** si estás en otro país.
