# 07 — Registro de decisiones

## DEC-001 — Frontend estático sin framework

- Fecha: 2026-11-18.
- Estado: aceptada.
- Responsable: implementación Wizard; aprobación final [PENDIENTE].
- Contexto: etapa 1 requiere interacción local, no servidor.
- Opciones: HTML/JS estático, React/Vite o backend desde el inicio.
- Decisión: módulos ES nativos y build de copia a `dist/`.
- Razón: menor peso, cero dependencias y publicación sencilla.
- Tradeoff: render manual y pruebas DOM sin framework.
- Riesgo aceptado: compatibilidad limitada a navegadores modernos.
- Revisión: cuando etapa 2 requiera comportamiento de servidor.

## DEC-002 — No usar los videos adjuntos

- Fecha: 2026-11-18.
- Estado: aceptada.
- Contexto: los videos pesan entre 2.8 y 6.8 MB y no pertenecen al personaje conductor de la encuesta.
- Decisión: usar seis escenas JPG optimizadas (~1.2 MB total).
- Razón: consistencia del robot, velocidad y menor distracción.
- Tradeoff: menos movimiento cinematográfico.
- Revisión: si medición real justifica video por pantalla.

## DEC-003 — Adoptar la arquitectura visual del sitio compartido

- Fecha: 2026-11-18.
- Estado: aceptada por instrucción del usuario.
- Contexto: la primera composición dividida se percibió menos resuelta.
- Decisión: escena a sangre, copy sobre degradado, eje editorial superior y progreso inferior.
- Razón: coincide mejor con la referencia preferida y utiliza plenamente el espacio negativo de las imágenes.
- Tradeoff: exige ajustes de encuadre y scroll específicos por móvil.
- Revisión: después de feedback visual del usuario.

## DEC-004 — Persistencia remota en dos tablas

- Fecha: 2026-11-19.
- Estado: aceptada e implementada.
- Contexto: una respuesta principal contiene entre tres y cinco contactos y ambos grupos necesitan operación distinta.
- Decisión: usar un webhook n8n que valida el esquema, escribe una fila en `Respuestas`, escribe de tres a cinco filas en `Contactos` y solo entonces confirma al sitio.
- Razón: mantiene el libro simple, rastreable por `submission_id` y compatible con seguimiento humano.
- Tradeoff: una falla después de la primera escritura puede dejar una operación parcial; la deduplicación remota es una mejora pendiente.
- Revisión: al definir retención, responsable operativo y automatización del seguimiento.

## DEC-005 — Esperar el recibo final de Excel Online

- Fecha: 2026-12-08.
- Estado: aceptada e implementada.
- Contexto: usuarios recibían un error aunque las filas sí aparecían en Excel. Una prueba real del webhook tardó aproximadamente 14 segundos en devolver `{ ok: true }`, casi igual al límite de 15 segundos del navegador.
- Decisión: ampliar a 60 segundos la espera del recibo final y conservar el reintento manual solo para una falla real o una espera superior a un minuto.
- Razón: evita abortar la conexión después de que n8n ya inició o completó las escrituras y reduce el riesgo de reintentos duplicados.
- Tradeoff: una falla real puede tardar más en hacerse visible; la interfaz mantiene el estado “Enviando…” durante la espera.
- Revisión: cuando n8n tenga deduplicación remota o una respuesta asíncrona con estado consultable.
