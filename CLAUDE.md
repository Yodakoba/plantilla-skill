# Guía de streaming centrada en el contenido

@cultura/CLAUDE-usuario.md

@TRASPASO.md

## Qué es este proyecto

Un servicio para Chile (y después Latinoamérica, Europa y EE. UU.) donde la
persona dice qué sigue —equipos, ligas, franquicias— y le responde dónde ver
cada cosa y cuál es la combinación de suscripciones más barata que lo cubre.
A futuro, alertas y calendario, y después gestionar o agregar suscripciones.

Parte de un análisis del mercado de streaming de nov. 2026, guardado en
`docs/analisis-mercado-2026-11.md`. Presentación original:
https://claude.ai/artifact/MGyCp36qQ6uzKYGXegWb9L. Plan de negocio (doc
vivo): https://claude.ai/artifact/GqMBbXGJsVFSYSHkK4TyqX.

Por ahora se entrega: el proyecto armado, el plan de negocio y la
verificación de precios de Chile. Todavía no hay código.

## Reglas fijas propias

- **Los precios y derechos llevan fuente y fecha.** Un precio sin página
  oficial abierta se marca *(por confirmar)*; nunca se rellena de memoria.
  (2026-11-28, al verificar precios: las fuentes no coincidían entre sí.)

## Dónde está cada cosa

- `docs/analisis-mercado-2026-11.md`: el análisis de partida.
- `docs/precios-chile.md`: precios de Chile con fuente, fecha y estado.
- Plan de negocio: doc vivo en Claude (link arriba), no en el repo.
- Hosting, dominio e integraciones: todavía no hay.

## Datos del negocio

**Confirmados**: ninguno todavía.

**Pendientes**: nombre del servicio; modelo de ingresos inicial (guía
gratis con afiliación o plan pagado); si se aceptan anuncios de apuestas;
precios oficiales de Chile; tabla de derechos deportivos 2026-27.

## Historial de cambios

- **2026-11-28**: se arma el proyecto desde `plantilla-skill` con su cultura
  de trabajo. Pedido del cliente: *"Sí, usarla"* y entregar *"1, 3 y 4"*
  (proyecto armado, plan de negocio, verificar precios de Chile).

## Skills

Viven en `.claude/skills/` y Claude Code los carga solo. **Se usan sin que el
cliente lo pida**:

- Al terminar un cambio, al abrir un PR, cuando el cliente diga *"regla:"* o
  *"mergea"* → skill `ritual-de-trabajo`.
- Al diseñar o cambiar una pantalla, ventana, ficha, lista o formulario de un
  panel de administración → skill `panel-playstation`.
- Al tocar una página de un sitio público, un landing o las traducciones →
  skill `sitio-elegante`.
- Al cerrar una etapa, al empezar un chat nuevo, o cuando el cliente hable de
  migrar, lanzar, mudar o pasar a producción → skill `traspaso-y-guias`.
