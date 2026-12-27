# PlayGround

## ANIMA: Infinite Destinies — prototipo jugable

Una aventura narrativa en español, responsive para PC y móvil. No necesita instalar dependencias: abre `index.html` directamente o sirve esta carpeta con `python3 -m http.server 3002`.

### Lo que funciona

- Creador de personaje (nombre, edad, origen y personalidad) y generación procedural desde una semilla: mundo, situación inicial, don, atributos y NPC.
- Campo de acción libre con resolución D20 real, modificador de atributo, dificultad contextual, éxito/fallo crítico y respuesta narrativa.
- Primeras acciones jugables: observar, conversar, combatir de forma abstracta, desplazarse, descansar, comerciar/oficios e ideas creativas.
- Estado persistente en `localStorage`, diario, memoria de decisiones, edición de identidad y exportación/importación JSON.
- UI inmersiva y adaptable; acciones sugeridas que sí ejecutan una acción.

### Alcance honesto

La narración en esta versión es un motor procedural local. **No hay integración con un modelo de IA** ni backend/base de datos multiusuario; no se envían datos a servicios externos. Combate avanzado, mapa/exploración espacial, inventario detallado, autonomía de NPC, relaciones, economía sistémica, familias/generaciones, arte de personajes y audio siguen pendientes. No se muestran como funciones activas. La arquitectura inicial está concentrada en `app.js` y debe separarse en módulos y servicios al añadir esas fases.

La persistencia está limitada al navegador actual. Usa **Exportar partida** para respaldar o mover una partida.

<!-- omgithub:readme:start -->
## 🚀 Build, play, and remix with OMGithub

**Created using [OMGithub.com](https://go.ondev.store/).**

[![OMGithub](https://img.shields.io/badge/OMGithub-Open%20project-orange?style=for-the-badge)](https://go.ondev.store/matiascorvalan016-design/PlayGround)
[![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&style=for-the-badge)](https://github.com/matiascorvalan016-design/PlayGround)

- 🎮 [Open the project](https://go.ondev.store/matiascorvalan016-design/PlayGround).
- ✨ [Remix this project](https://go.ondev.store/matiascorvalan016-design/PlayGround?remix=1).
- 💻 [Explore the source](https://github.com/matiascorvalan016-design/PlayGround).
- 🛠️ [Check build runs](https://github.com/matiascorvalan016-design/PlayGround/actions).
- 🐛 [Report an issue](https://github.com/matiascorvalan016-design/PlayGround/issues).
- 👤 [Explore the creator's projects](https://go.ondev.store/matiascorvalan016-design).
- 🌍 [Create with OMGithub](https://go.ondev.store/).
<!-- omgithub:readme:end -->
