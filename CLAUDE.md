# <Nombre del proyecto>

> **Este proyecto parte de `plantilla-skill`**: trae la cultura de trabajo
> (`cultura/`) y los skills (`.claude/skills/`), y nada más.
> **Al partir, preguntarle al cliente si quiere usar esta cultura de trabajo.**
> Si dice que no, se borran `cultura/`, `.claude/skills/` y esta cabecera.
>
> **Lo primero**: reemplazar esta cabecera por lo propio del proyecto. Crear su
> `TRASPASO.md` con la plantilla del skill `traspaso-y-guias`
> (`.claude/skills/traspaso-y-guias/plantilla-traspaso.md`) y agregar acá la
> línea `@TRASPASO.md`.

@cultura/CLAUDE-usuario.md

## Qué es este proyecto

<Qué es, para quién y qué se entrega.>

## Reglas fijas propias

<Las del proyecto. Cuando el cliente diga *"regla: …"*, se anota acá en la
misma pasada, con la fecha y su frase. Si vale para todos los proyectos,
también en `cultura/` o en el skill que corresponda.>

## Dónde está cada cosa

<Carpetas, hosting, dominio, integraciones.>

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
