# Fuentes abiertas — lanzador manual (prototipo 0.3)

Directorio unificado para filtrar fuentes por nombre, tema o categoría, seleccionar las pertinentes, abrirlas manualmente en pestañas y llevar una checklist temporal.

## Ejecutar y editar

Abre `index.html` en un navegador moderno. Edita `sources.js` para añadir o actualizar fuentes; edita `index.html` para cambiar la interfaz y el flujo.

## Qué hace la checklist

- Solo registra en memoria de la pestaña qué fuentes se seleccionaron y marcaron como consultadas.
- Se borra al recargar o cerrar la página. No usa cookies, almacenamiento local, servidor o base de datos.
- No contiene campos para cédula, nombre, placa, referencia de caso ni resultados.
- El botón de apertura coordinada intenta abrir cada enlace en una pestaña; el navegador puede bloquear pestañas emergentes. También existe un enlace individual por tarjeta.

## Límites

- No envía datos personales a ningún portal, no inicia sesión, no extrae ni guarda resultados.
- No incluye scraping, automatización de navegador, OCR ni llamadas API.
- No evade CAPTCHA, autenticación ni controles del portal.
- Los estados son notas de revisión técnica/administrativa, no resultados de consultas personales.
- Fuentes de salud, antecedentes, Registro Social, electorales y similares requieren evaluación jurídica reforzada y no deben incorporarse a una búsqueda generalizada.
- Para producción institucional, documentar por fuente finalidad, base jurídica, autorización/convenio, términos, minimización, retención, seguridad y auditoría.
