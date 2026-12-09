# 09 — Entrega / El Orbe

## Activos entregados

- [x] Código fuente y reglas del repositorio.
- [x] Sitio público en Netlify y hosting alterno identificado en `.openai/hosting.json`.
- [x] Esquema, retención local y borrado documentados.
- [x] Cero credenciales incrustadas.
- [x] Arquitectura, decisiones y operación documentadas.
- [x] Evidencia de Prueba de Fuego incluida.
- [x] Build y publicación documentados.
- [x] Workflow n8n publicado y conectado a Excel.
- [ ] Costos y responsables de operación.
- [ ] Política de privacidad y operación de contactos.
- [ ] Soporte y aceptación final.

## Propiedad y límites

| Activo | Dueño | Acceso | Licencia / dependencia | Exportación |
|---|---|---|---|---|
| Código del sitio | Wizard | Repositorio local | Propio | Completa |
| Escenas y logo adjuntos | Wizard / [PENDIENTE confirmar] | Dentro del proyecto | Recursos proporcionados | Archivos optimizados |
| Fuentes Barlow, Inter Tight e IBM Plex Mono | Terceros | Google Fonts | Licencias upstream | Sustituibles |
| Hosting Netlify | Equipo Wizard | Proyecto `encuesta-wizard` | Servicio tercero | Build estático en `dist/`; código portable |
| Hosting Sites | Cuenta de Wizard | Proyecto alterno | Servicio tercero | Código portable |
| Borrador | Usuario final | Solo pestaña | `sessionStorage` | JSON en memoria; sin export UI |
| Respuestas y contactos | Wizard | OneDrive + OAuth de n8n | Microsoft 365 | Libro Excel con dos tablas |

## Claims verificables

| Claim mostrado | Evidencia | Fuente / fecha | Aprobado por |
|---|---|---|---|
| “≈ 3 minutos” | Objetivo del brief, no medición real | Brief 2026-11-18 | [PENDIENTE] |
| “Encuesta enviada” | n8n responde después de guardar la respuesta y los contactos | Prueba de producción 2026-11-19 | Implementación |

## Aceptación

- Versión entregada: 1.3.2-live.
- Fecha de publicación en Netlify: 2026-12-08.
- URL pública: `https://encuesta-wizard.netlify.app`.
- Administración: `https://app.netlify.com/projects/encuesta-wizard`.
- Build: `python3 scripts/build.py`; publicar el contenido de `dist/`.
- Aceptado por: [PENDIENTE].
- Pendientes: privacidad y retención, operación, deduplicación remota y medición.
