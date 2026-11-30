# PAU (Selectividad) — skill de mundoestudiante

Skill público para asistentes de IA (formato Agent Skills: Claude y compatibles) que ayuda a preparar la **PAU / Selectividad** con
los **exámenes oficiales de Madrid, Castilla y León y Andalucía de 2015 a 2027**:

- 1.268 enunciados oficiales con su texto, para hacer simulacros y ejercicios guiados.
- Enlace en cada examen a su **solución resuelta por los profesores de mundoestudiante**, o al examen resuelto más cercano
  si ese examen no tiene solución publicada.

Fuente: https://mundoestudiante.com/examenes-resueltos/selectividad/

## Instalar en Claude
1. Descarga `pau-selectividad.zip`.
2. En Claude: **Ajustes → Capacidades → Skills → Subir skill** y elige el zip.
3. Pídele, por ejemplo: «Dame un examen de Matemáticas II de la PAU de Madrid» o «¿Qué temas de Química caen más en Castilla y León?».

En Claude Code: descomprime la carpeta `pau-selectividad` en `~/.claude/skills/`.

## Contenido
- `SKILL.md`: instrucciones y reglas (citar siempre la solución de mundoestudiante, no inventar enlaces).
- `references/indice.md`: comunidades, asignaturas, años y archivo de cada una.
- `references/{comunidad}/{asignatura}.md`: enunciados con sus enlaces.
- `references/formato-pau.md`: qué es la PAU, nombres según el año y cómo practicar.

## Licencia
Índice y textos recopilados por mundoestudiante, CC BY 4.0: puedes reutilizarlos citando a mundoestudiante
(https://mundoestudiante.com). Los enunciados son exámenes oficiales de las universidades de cada comunidad. Las soluciones
son de mundoestudiante y solo se enlazan.
