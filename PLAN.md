# Plan de Clases — Documento Vivo

> Plan modular de 1 sesión semanal de 60 min. Abierto/continuo. Se actualiza después de cada sesión.

---

## Contexto del estudiante

- **Edad:** 13 años
- **Conocimientos previos:** sintaxis básica de Python; ya descargó un Unix y le hizo una GUI simple
- **Intereses:** sistemas operativos, seguridad informática, open source, Minecraft, Geometry Dash, Roblox, tennis
- **Personalidad:** curioso, experimenta por su cuenta, le interesa la historia y el "por qué" de las cosas

## Stack del estudiante

- **Editor:** VS Code (con terminal integrada)
- **SO:** (completar)
- **Git:** se va instalando si hace falta en sesión 1

---

## Estructura de cada sesión (60 min)

| Bloque | Tiempo | Contenido |
|---|---|---|
| Check-in y review del desafío | 5–10 min | Qué hizo, qué falló, qué aprendió |
| Teoría / concepto del día | 10–15 min | Conversación + ejemplos, NO slides largas |
| Práctica guiada (pair programming) | 25–30 min | Pair programming en VS Code |
| Desafío para casa + commit | 5 min | Lo que va al portafolio |

**Regla de oro:** si no se puede commitear a GitHub, no se hizo. Todo deja rastro.

---

## FASE 1 — Git, Terminal y Cultura SO

Objetivo: que termine la fase con su SO publicado en GitHub con sprints corriendo, manejo cómodo de terminal, y comprensión histórica de por qué Unix/Linux son como son.

### Sesión 1 — Git y GitHub: por qué existen ✅

**Sesión inaugural. NO subir su SO todavía — es muy abrupto.**

- Historia: Linus → Git → GitHub
- Modelo mental: commits como fotos, los 3 estados (working/staging/repository)
- **Práctica A:** crear su **GitHub Profile README** (el repo con el mismo nombre del usuario)
  - Configurar Git (`user.name`, `user.email`)
  - Crear repo en GitHub con README
  - `git clone` a su compu, abrir en VS Code
  - Editar README desde VS Code
  - Ver el cambio en el panel Source Control
  - `git add`, `git commit`, `git push` desde terminal integrada
  - Ver el perfil transformado → momento WOW
- **Práctica B (colaborativo):** se agrega como collaborator al repo del curso
  - Clonar repo del curso
  - Editar `ESTUDIANTES.md` agregando su entrada
  - Commit y push directo a main (sin branches todavía)
  - Su nombre aparece en el repo del profesor
- **Desafío:** mejorar el Profile README con badges, imágenes, 3+ commits durante la semana

### Sesión 2 — Publicar el sistema operativo

Ahora sí, con confianza en Git y un ejemplo simple a sus espaldas.

- Repaso del flujo Git con el desafío de la sesión 1
- Crear repo para su SO en GitHub
- Estructurar la carpeta del SO (mover archivos a `src/`, agregar `docs/`, `screenshots/`)
- `.gitignore` (binarios, compilados, archivos del editor)
- README serio para el SO (qué hace, cómo correrlo, screenshots, roadmap)
- Elegir licencia: MIT vs GPL (esta conversación le va a fascinar — GPL es lo que usa Linux)
- Primer commit, primer push del SO
- **Desafío:** sumar screenshots reales del SO funcionando, mejorar el README

### Sesión 3 — La terminal: el verdadero panel de control

- Filosofía Unix: "do one thing well"
- Historia rápida: sh → bash → zsh → fish
- Navegación: `pwd`, `ls -la`, `cd`, `tree`, `file`
- Manipulación: `touch`, `mkdir`, `cp`, `mv`, `rm` (con la charla de seguridad de `rm -rf`)
- Visualización: `cat`, `less`, `head`, `tail`
- **El concepto que cambia su cerebro:** pipes y redirección (`|`, `>`, `>>`, `<`)
- Ejemplo que impresiona: `history | awk '{print $2}' | sort | uniq -c | sort -rn | head`
- **Desafío:** escribir su cheatsheet personal de terminal, commitearlo en `docs/terminal-cheatsheet.md` del SO

### Sesión 4 — Historia de los sistemas operativos

Sesión 60% conversación, 40% práctica. Va a amar esta sesión.

- Los 50-60: sin SO. Tarjetas perforadas.
- Multics: el ambicioso fracaso brillante
- 1969: Unix nace en Bell Labs. Ken Thompson + Dennis Ritchie. C nace junto a Unix.
- Filosofía Unix
- Años 80: BSD vs System V, las demandas, el caos
- 1991: el post de Linus en comp.os.minix
- Movimiento del software libre: GNU, Stallman, GPL
- macOS = BSD por dentro
- Práctica corta: `uname -a`, `cat /etc/os-release`, `ls /`, `man hier`
- **Desafío:** investigar un SO histórico (Multics, BSD, Plan 9, BeOS, Haiku, TempleOS, lo que quiera) y escribir 1 página en `docs/historia/<nombre>.md` del repo del SO

### Sesión 5 — Git intermedio: ramas y pull requests

- ¿Qué es una rama? (analogía: línea temporal alternativa, como en videojuegos de elección múltiple)
- Por qué nunca trabajar en `main` directo
- Pull Requests: el momento "código en revisión"
- Hacer juntos un PR de algo al repo del SO usando ramas
- Code review real: el profe pide cambios en el PR
- **Desafío:** mínimo 3 PRs nuevos en su SO con cambios reales

### Sesión 6 — Sprint planning: el SO como proyecto

Sesión de "project management" puro.

- ¿Qué es Agile? ¿Qué es un sprint?
- Issues, labels, milestones en GitHub
- Definition of Done
- Brainstorm de features para su SO (él propone, profe modera)
- Crear issues con descripción, labels, estimación (S/M/L/XL)
- Milestone "Sprint 1"
- Project Board: Backlog → Sprint Actual → En Progreso → Review → Done
- Elegir 3-5 features para el primer sprint
- **Desafío:** empezar la primera feature en una rama

### Sesiones 7-8 — Ejecución del Sprint 1

Pair programming puro. El profe actúa como tech lead.

- Crear rama → implementar → probar → commit → push → PR → code review → merge
- Al final: retrospectiva, CHANGELOG actualizado, release v0.1.0 con tag y release notes
- **Demo Day interno:** que presente su SO formalmente, 5 minutos

---

## FASE 2 — Python al servicio de su SO (después de sesión 8)

Python entra como herramienta para extender su SO:

- Scripts para automatizar tareas
- Mini-apps GUI con tkinter para su SO
- Un package manager simple
- Su propia shell experimental en Python

(El plan detallado de Fase 2 se arma después de cerrar Fase 1.)

---

## FASE 3 — Direcciones según interés

A los 14-15 con esta base, puede elegir:

- **Seguridad informática:** OSCP path, CTFs (picoCTF, HackTheBox, OverTheWire), bug bounty
- **Backend serio:** PostgreSQL, FastAPI, Docker, deployments
- **Sistemas / low-level:** C, Rust, escribir su propio shell o intérprete
- **Game dev:** Godot con GDScript, modding de Minecraft
- **Open source maintainer:** mantener un proyecto propio que use gente real

---

## Principios pedagógicos

1. El código se lee más que se escribe
2. Si no hay test, no funciona (introducir `pytest` cuando llegue Python)
3. Commits chicos y frecuentes
4. Leer código ajeno es 50% del trabajo
5. Stack Overflow, docs y LLMs son herramientas legítimas, pero entender > copiar
6. Cuando algo falla, el bug está casi siempre en tu código, no en la librería
7. Borrar código se siente bien cuando aprendés a hacerlo

---

## Notas del profesor (post-sesión)

Espacio para llevar registro de qué funcionó, qué costó, qué hay que ajustar.

### Sesión 1 — (fecha)
- (anotar después de darla)

### Sesión 2 — (fecha)
- (anotar después de darla)

---

*Este documento se commitea cada vez que se modifica. El historial de Git muestra la evolución del plan.*
