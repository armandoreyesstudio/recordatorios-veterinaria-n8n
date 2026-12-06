# Plantillas de mensaje de WhatsApp

WhatsApp exige que los mensajes que inicia el negocio usen una **plantilla aprobada por Meta**. Crea esta en el Administrador de WhatsApp:

- **Nombre:** `recordatorio_vacuna`
- **Categoría:** Utilidad
- **Idioma:** Español (`es`)
- **Cuerpo:**

```
Hola {{1}} 👋 Te recordamos que a {{2}} le toca su {{3}} el día {{4}}.
Responde a este mensaje si quieres agendar o cambiar la fecha. ¡Te esperamos! 🐾
```

| Variable | Se llena con |
|---|---|
| `{{1}}` | Nombre del dueño |
| `{{2}}` | Nombre de la mascota |
| `{{3}}` | Tipo (vacuna, desparasitación, control) |
| `{{4}}` | Fecha en formato DD/MM/AAAA |

Si usas otro nombre de plantilla o idioma, cámbialo también en el nodo **Enviar WhatsApp** del flujo.
