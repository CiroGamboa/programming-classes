# Clases de Programación

> Material del curso de programación para un estudiante de 13 años. Foco en Git, terminal, sistemas operativos y Python — con un enfoque muy práctico y proyectos reales.

**Ver las slides:** https://TU-USUARIO.github.io/clases-programacion/

---

## Estructura del repo

```
clases-programacion/
├── index.html          ← Landing del curso (lista de sesiones)
├── PLAN.md             ← Plan completo de clases (documento vivo)
├── ESTUDIANTES.md      ← Lista de estudiantes (para ejercicio colaborativo)
├── docs/
│   └── guia-profesor-sesion1.md   ← Guía detallada del profe
└── sesion1/
    └── index.html      ← Slides de la sesión 1
```

## Filosofía del curso

- **Práctica > teoría.** Cada sesión termina con algo que se puede ver, commitear o mostrar.
- **Trabajar como un ingeniero de verdad.** Git, terminal, code review, sprints — desde el día uno.
- **Construir un portafolio público.** Todo lo que aprende deja rastro en GitHub.
- **Conectar con sus intereses.** Sistemas operativos, seguridad, open source y videojuegos son los ganchos.

## Sesiones

| # | Tema | Estado |
|---|---|---|
| 01 | Git y GitHub: por qué existen | ✅ Lista |
| 02 | Publicar el sistema operativo del estudiante | 🔜 Próxima |
| 03 | Terminal: el verdadero panel de control | 🔜 Próxima |
| 04 | Historia de los sistemas operativos | 📋 Planificada |
| 05 | Git intermedio: ramas y pull requests | 📋 Planificada |
| 06 | Sprint planning del SO | 📋 Planificada |

Ver [PLAN.md](./PLAN.md) para el plan completo y actualizado.

## Cómo se publica este sitio

GitHub Pages, deploy automático desde la rama `main`, carpeta raíz.

URLs:
- `https://TU-USUARIO.github.io/clases-programacion/` → Landing
- `https://TU-USUARIO.github.io/clases-programacion/sesion1/` → Slides sesión 1

## Cómo agregar una sesión nueva

```bash
mkdir sesionN
# copiar las slides nuevas como sesionN/index.html
# actualizar el index.html de la raíz (sacar "disabled" y poner href)
git add .
git commit -m "feat: agregar slides de sesión N"
git push
```

## Licencia

[MIT](./LICENSE) — usá, modificá, compartí.
