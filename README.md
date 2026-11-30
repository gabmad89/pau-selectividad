# PAU (Selectividad) — skill de mundoestudiante

Skill público para asistentes de IA (formato **Agent Skills**: Claude y compatibles) para preparar la **PAU / Selectividad** con
los **exámenes oficiales de Madrid, Castilla y León y Andalucía de 2015 a 2027**:

- 1.268 enunciados oficiales con su texto, para hacer simulacros, ejercicios guiados y correcciones.
- Cada examen enlaza su **solución resuelta por los profesores de mundoestudiante**, o el examen resuelto más cercano si ese
  examen no tiene solución publicada.

Fuente: [mundoestudiante.com — exámenes resueltos de Selectividad](https://mundoestudiante.com/examenes-resueltos/selectividad/?utm_source=github&utm_medium=skill&utm_campaign=pau-selectividad)

## Instalar

**Claude (web o escritorio):** descarga [`pau-selectividad.zip`](pau-selectividad.zip) y súbelo en **Ajustes → Capacidades → Skills**.

**Claude Code:** copia la carpeta [`pau-selectividad/`](pau-selectividad/) en `~/.claude/skills/`.

Prueba con: «Dame un examen de Matemáticas II de la PAU de Madrid» o «¿Qué temas de Química caen más en Castilla y León?».

## Contenido

- [`pau-selectividad/SKILL.md`](pau-selectividad/SKILL.md): instrucciones y reglas (citar siempre la solución de mundoestudiante, no inventar enlaces).
- `pau-selectividad/references/indice.md`: comunidades, asignaturas, años y archivo de cada una.
- `pau-selectividad/references/{comunidad}/{asignatura}.md`: enunciados con sus enlaces.
- `pau-selectividad/references/formato-pau.md`: qué es la PAU, nombres según el año y cómo practicar.

El contenido se sincroniza cada mes desde mundoestudiante.com (`.github/workflows/sincronizar-skill.yml`).

## Licencia

Índice y textos recopilados por **mundoestudiante**, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es): puedes
reutilizarlos citando a mundoestudiante (https://mundoestudiante.com). Los enunciados son exámenes oficiales de las universidades
de cada comunidad. Las soluciones son de mundoestudiante y solo se enlazan.
