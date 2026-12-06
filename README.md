# Recordatorios para veterinarias por WhatsApp (n8n)

Plantillas abiertas de [n8n](https://n8n.io) para que clínicas veterinarias y pet shops envíen **recordatorios automáticos por WhatsApp** a los dueños de mascotas: vacunas, desparasitaciones y controles.

Hecho en Cochabamba, Bolivia, pensado para negocios pequeños de Latinoamérica que no tienen acceso a software de gestión veterinaria accesible y en español.

> **Estado:** proyecto en etapa temprana. El sistema está funcionando en una clínica piloto en Cochabamba. Las plantillas de este repositorio son una versión generalizada y sin datos reales de clientes.

## ¿Qué hace?

1. Todos los días a las 9:00 revisa una hoja de Google Sheets con los pacientes (mascotas).
2. Detecta qué mascotas tienen una vacuna, desparasitación o control en los próximos días.
3. Envía un mensaje de WhatsApp al dueño usando la API oficial de WhatsApp Business (Cloud API de Meta).
4. Marca en la hoja que el aviso ya se envió para no repetirlo.

```
Programación diaria → Leer hoja → Filtrar próximos → Enviar WhatsApp → Marcar enviado
```

## ¿Qué necesitas?

- Una instancia de n8n (n8n Cloud o instalada en tu propio servidor)
- Una cuenta de Google con Google Sheets
- Una cuenta de WhatsApp Business Platform (Cloud API de Meta) con una plantilla de mensaje aprobada

## Contenido del repositorio

| Carpeta | Contenido |
|---|---|
| `workflows/` | Flujo de n8n listo para importar |
| `plantilla/` | Estructura de la hoja de pacientes (CSV con datos de ejemplo ficticios) |
| `docs/` | Guía de instalación y texto de las plantillas de WhatsApp |

Empieza por [docs/instalacion.md](docs/instalacion.md).

## Hoja de ruta

- [x] Recordatorios automáticos de vacunas y desparasitación
- [ ] Plantillas para promociones segmentadas por especie
- [ ] Asistente conversacional con IA por WhatsApp para reagendar citas sobre una agenda única de la clínica
- [ ] Guías en video en español (canal de YouTube "Enfoque de Administrador")

## Contribuir

Las contribuciones son bienvenidas: nuevos flujos, mejoras a la documentación, traducciones o adaptaciones a otros países. Mira [CONTRIBUTING.md](CONTRIBUTING.md).

## Privacidad

Nunca subas datos reales de clientes a este repositorio. Los datos de `plantilla/` son ficticios.

## Licencia

MIT — puedes usarlo, modificarlo y distribuirlo libremente. Ver [LICENSE](LICENSE).

---

## English

Open-source [n8n](https://n8n.io) templates that let small veterinary clinics and pet shops send **automated WhatsApp reminders** (vaccinations, deworming, check-ups) to pet owners, using Google Sheets and the official WhatsApp Business Cloud API.

Built in Cochabamba, Bolivia, for small Latin American businesses that lack affordable, Spanish-language clinic management software. Early-stage project: currently running at one pilot clinic. Templates here are generalized and contain no real client data.

Author: Armando Reyes
