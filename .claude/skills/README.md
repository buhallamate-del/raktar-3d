# Skills

Hat Three.js skill a [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) repóból (MIT licenc, lásd `LICENSE-threejs-game-skills`), átnézve és ehhez a projekthez igazítva:

| Skill | Mire |
|---|---|
| `threejs-debug-profiler` | hibakeresés, teljesítménymérés (draw call, textúra, memória) |
| `threejs-qa-release` | végigjátszás-ellenőrzés, mobil, canvas-inspektor, kiadás előtti ellenőrzés |
| `threejs-gameplay-systems` | játékmenet, irányítás, ütközés, „game feel” |
| `threejs-game-ui-designer` | HUD, menük, érintéses vezérlés |
| `threejs-aaa-graphics-builder` | anyagok, fények, grafikai minőség |
| `threejs-aaa-vfx-builder` | effektek (robbanás, lövés, becsapódás) |

Változtatások az eredetihez képest:
- Kimaradt a négy API-kulcsot igénylő skill (director, 3d/image/audio generátor), a Codex-hez való `agents/` fájlok, és a Vite/TypeScript kezdőprojekt (`create_threejs_game.py` + `assets/threejs-vite-game`).
- Minden SKILL.md elején projekt-szabály áll: sima JS, `vendor/three`, nincs build, ne migráljon Vite/TS-re.
- A director `evidence-manifest.md` referenciája átkerült a `threejs-qa-release/references/` alá.
