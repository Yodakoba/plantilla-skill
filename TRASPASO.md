# Traspaso: guía de streaming centrada en el contenido (estado al 2026-11-28)

Para quien retoma el proyecto en un chat nuevo, sin haber visto los
anteriores. **Este archivo es el mapa**; el detalle de cada decisión vive en
`CLAUDE.md`, ordenado por tema y con fecha.

| Archivo | Qué tiene | Cuándo se carga |
|---|---|---|
| `CLAUDE.md` | Las reglas fijas y el detalle de cada decisión | Siempre (y este archivo, que importa) |
| `TRASPASO.md` | El mapa | Siempre |
| `docs/analisis-mercado-2026-11.md` | El análisis de partida | Al hablar del mercado |
| `docs/precios-chile.md` | Precios con fuente, fecha y estado | Al tocar precios o la calculadora |

Lo marcado **(por confirmar)** es algo que no quedó comprobado: hay que
preguntarlo o mirarlo antes de darlo por hecho.

> **Varios chats, de distintos modelos, trabajan a la vez en este proyecto.**
> Al empezar y antes de pedir el *"mergea"*: `git fetch origin main`. Al
> cerrar cada etapa: dejar acá una línea de lo que se hizo.

---

## 0. Estado en una mirada

- 2026-11-28: proyecto armado con la cultura de trabajo; plan de negocio
  escrito en un doc vivo; precios de Chile revisados, **todos por
  confirmar** (la red de la sesión no abrió los sitios).
- Sigue: confirmar precios en páginas oficiales y armar la tabla de
  derechos 2026-27.

---

## 1. El sistema

Guía para Chile: la persona elige qué sigue (equipos, ligas, franquicias) y
recibe dónde ver cada cosa y el pack de suscripciones más barato. Etapas:
guía y calculadora → alertas y calendario → gestión o agregación. Plan de
negocio: https://claude.ai/artifact/GqMBbXGJsVFSYSHkK4TyqX.

## 2. Arquitectura y stack

- **El repo**: `plantilla-skill` en GitHub (por confirmar si es público).
- **Hosting, dominio, integraciones, variables de entorno**: todavía no hay.

## 3. Flujos críticos

Todavía no hay código.

## 4. Lo que se hizo

| PR / etapa | Qué |
|---|---|
| Arranque (2026-11-28) | `CLAUDE.md`, `TRASPASO.md`, análisis y precios en `docs/`; plan de negocio en doc vivo |

## 5. Decisiones tomadas y por qué

- **Se usa la cultura de trabajo de `plantilla-skill`** (2026-11-28): el
  cliente dijo *"Sí, usarla"*.
- **Precios con fuente y fecha, nunca de memoria** (2026-11-28): las fuentes
  de búsqueda no coincidían entre sí.

## 6. Problemas conocidos y lo que no hay que romper

**Sin resolver o asumido**
- La red de la sesión no llega a los sitios de precios (disneyplus.com,
  mercadolibre.cl, nba.com, comparadores). Hay que habilitarlos o que el
  cliente confirme a mano.
- Precio de NBA League Pass y DGO en Chile: sin dato.

## 7. Pendientes, en orden

| # | Qué | Siguiente paso concreto | Quién |
|---|---|---|---|
| 1 | Precios oficiales | Abrir cada página oficial y marcar *confirmado* en `docs/precios-chile.md` | Claude (con red) o cliente |
| 2 | Derechos 2026-27 | Tabla LaLiga, Champions, NBA → servicio en Chile | Claude |
| 3 | Afiliados | Qué servicios tienen programa en Chile y cuánto pagan | Claude busca, cliente contacta |
| 4 | Modelo inicial | Guía gratis con afiliación o plan pagado; anuncios de apuestas sí o no | Cliente |
| 5 | Prototipo | Página: elijo equipos → dónde verlo y pack más barato | Claude, al aprobarse |

## 8. Convenciones del código

Todo en español. Dinero en pesos enteros, fechas `AAAA-MM-DD` como texto.
Lógica pura con pruebas (la calculadora del pack más barato es lo primero que
las lleva).

## 9. Las reglas

Las de `cultura/CLAUDE-usuario.md` y las propias de `CLAUDE.md`: precios y
derechos con fuente y fecha.

## 10. Mantener este archivo

Al terminar cada etapa se actualiza: el estado (sección 0), lo hecho (4), las
decisiones nuevas (5), los problemas (6) y los pendientes (7).
