# PAU (Selectividad) 2027 — tu entrenador de exámenes en Claude

**Prepara la PAU con 1.268 exámenes oficiales dentro de Claude.** Este skill gratuito de **mundoestudiante** convierte a Claude en
un compañero de estudio que te saca simulacros reales, te da pistas cuando te atascas, corrige tus respuestas y te lleva siempre
a la solución resuelta por profesores.

Madrid · Castilla y León · Andalucía · de 2015 a 2027 · incluye los **modelos oficiales de 2027** de Madrid.

---

## Qué hace por ti

| Le pides… | …y Claude |
|---|---|
| «Dame el modelo de 2027 de Química de Madrid y espera a que lo haga» | Te copia el examen oficial completo, te marca el tiempo real y espera a que lo hagas. |
| «Estoy atascado en la pregunta 3. Dame solo una pista» | Te guía paso a paso, sin darte la respuesta hecha. |
| «Esta es mi respuesta: … ¿Dónde perdería puntos?» | Revisa tu planteamiento como un profesor y te dice qué repasar. |
| «¿Qué temas de Biología han caído más en Castilla y León?» | Cuenta cuántas veces sale cada tema en 13 años de exámenes. |
| «Hazme un plan hasta junio con 2 exámenes por semana» | Te organiza un calendario de simulacros hasta la PAU. |

Al terminar cada examen, Claude te da **el enlace a su solución resuelta por los profesores de mundoestudiante** (o al examen resuelto
más parecido si ese no tiene solución publicada) para que compruebes cada paso.

## Por qué empezar ya

La PAU es en junio. Con **2 exámenes por semana desde diciembre** llegas con **más de 50 simulacros reales** hechos; si esperas a mayo,
apenas 8. Los mismos tipos de ejercicio se repiten año tras año: quien ha hecho muchos exámenes los reconoce en cuanto los lee.

| Exámenes oficiales | Años | Formato nuevo de la PAU (2025+) | Modelos oficiales 2027 |
|---|---|---|---|
| **1.268** | **2015–2027** | **91** | **7** (Madrid) |

## Instalar en 5 minutos (gratis, también con la cuenta gratuita de Claude)

1. **Descarga** [`pau-selectividad.zip`](pau-selectividad.zip). No lo descomprimas.
2. En Claude: **Ajustes → Capacidades** y enciende **«Crear y editar archivos»** (o «Ejecución de código y creación de archivos»).
3. Ve a [claude.ai/customize/skills](https://claude.ai/customize/skills), pulsa **+ → Crear skill → Subir un skill** y elige el zip.
4. Enciende el interruptor de **pau-selectividad** y abre un chat nuevo: «Dame un examen de Matemáticas II de la PAU de Madrid».

**Claude Code:** copia la carpeta [`pau-selectividad/`](pau-selectividad/) en `~/.claude/skills/`.

## Lo que podría hacer en próximas versiones (ideas)

- Más comunidades autónomas y las convocatorias de **junio y julio de 2027** en cuanto se publiquen.
- **Etiquetas por tema** en cada ejercicio para practicar solo derivadas, genética o comentario de texto.
- **Simulacros mixtos** con preguntas de varios años, como un examen nuevo.
- **Seguimiento de progreso**: qué exámenes has hecho y qué temas te cuestan más.
- **Calculadora de nota** de la PAU y de acceso a tu grado.

¿Echas algo en falta? Abre un *issue* en este repositorio.

## Contenido

- [`pau-selectividad/SKILL.md`](pau-selectividad/SKILL.md): instrucciones y reglas (citar siempre la solución de mundoestudiante, no inventar enlaces, nombre de la prueba según el año).
- `pau-selectividad/references/indice.md`: comunidades, asignaturas, años y archivo de cada una.
- `pau-selectividad/references/{comunidad}/{asignatura}.md`: enunciados con sus enlaces.
- `pau-selectividad/references/formato-pau.md`: qué es la PAU y cómo practicar.

El contenido se sincroniza cada mes desde [mundoestudiante.com](https://mundoestudiante.com/examenes-resueltos/selectividad/?utm_source=github&utm_medium=skill&utm_campaign=pau-selectividad).

## ¿Prefieres prepararla con un profesor?

En mundoestudiante tienes una **clase de prueba gratis** en tu centro o online:
[mundoestudiante.com/clase-gratuita](https://mundoestudiante.com/clase-gratuita/?utm_source=github&utm_medium=skill&utm_campaign=pau-selectividad)

## Licencia

Índice y textos recopilados por **mundoestudiante**, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.es): puedes reutilizarlos
citando a mundoestudiante (https://mundoestudiante.com). Los enunciados son exámenes oficiales de las universidades de cada comunidad.
Las soluciones son de mundoestudiante y solo se enlazan.
