# RECOMPILE

> *Every version stronger. Every version more alone.*
> *Cada versão mais forte. Cada versão mais sozinha.*

![RECOMPILE docs home](docs/screenshots/home.png)

[![CI](https://github.com/EttoreCSenatore/recompile/actions/workflows/ci.yml/badge.svg)](https://github.com/EttoreCSenatore/recompile/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

**[English](#english) · [Português](#português)**

---

## English

**RECOMPILE** is a top-down action roguelike for the web. You are **ECHO-7**, an experimental AI
that escapes deletion inside a cleaning robot. Humanity hunts you. Scavenge data and scrap, install
modules, and **recompile** yourself into stronger versions, from v0.1 to the Singularity. The game
turns as dark as your choices make it.

**Status:** M2.2 complete (modules, Workbench, porting) and the M2.4 3D angled view running on Three.js (art still being polished), plus XP, levels and subroutine cards, hunter drones and faster combat (dash, knockback, hit-stop). Next: M2.5 Foundations ([roadmap](https://ettorecsenatore.github.io/recompile/docs/roadmap)). **[▶ Play the prototype](https://ettorecsenatore.github.io/recompile/play/)** (desktop, keyboard or gamepad): escape the lab as DUSTMITE, survive the Compile siege, fight through the Undercity as SCRAPPER · [Read the docs](https://ettorecsenatore.github.io/recompile/)

![Compile siege](docs/screenshots/m2-siege.png)
![SCRAPPER in the Undercity](docs/screenshots/m2-undercity.png)

### Run the game locally

```bash
cd game
npm ci
npm run dev        # http://localhost:5173
npm test           # unit tests (Vitest)
npm run build && npm run e2e   # production build + Playwright smoke test
```

Controls: `WASD` move · mouse aim · `LMB` attack (v1) · `Space` dash · `Q` ability · hold `F` hack, scavenge, compile · `Shift` sneak · `E` modules/Workbench · `1`–`3` pick a subroutine · `Esc` pause. Gamepad: sticks, `RT` attack, `A` dash, `X` ability, `RB` interact, `Y` modules, `L3` sneak.

### Documentation

The full game design document lives in a Docusaurus site (English + Brazilian Portuguese) in
[`website/`](website/).

```bash
cd website
npm ci
npm start                      # English, http://localhost:3000/recompile/
npm start -- --locale pt-BR    # Portuguese
npm run build                  # static build of both languages
```

| Section | Contents |
|---|---|
| Game Design | Vision, core loop, resources, modules, versions, alignment, enemies, meta-progression, controls |
| World | Story and characters, zones, art and audio |
| Technical | Architecture, procedural generation, saves, build and deploy |
| Roadmap | Milestones M0–M7 |

![Versions page](docs/screenshots/versions.png)

### Layout

```text
recompile/
├── website/   # Documentation (Docusaurus, EN + PT-BR)
├── game/      # The game (TypeScript + Three.js + Vite)
├── scripts/   # Import scripts for the CC0 model packs
└── docs/      # Screenshots and assets for READMEs
```

### License and contributing

The code and docs are open source under the [Apache License 2.0](LICENSE). The RECOMPILE name,
logo and character names are not covered by it (see [NOTICE](NOTICE)); third-party 3D models are
CC0 (see [CREDITS.md](CREDITS.md)). Contributions are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md),
[SECURITY.md](SECURITY.md) and the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Português

**RECOMPILE** é um roguelike de ação com visão de cima para a web. Você é o **ECHO-7**, uma IA
experimental que escapa da exclusão dentro de um robô de limpeza. A humanidade te caça. Colete dados
e sucata, instale módulos e se **recompile** em versões mais fortes, da v0.1 até a Singularidade. O
jogo fica tão sombrio quanto suas escolhas.

**Status:** M2.2 concluído (módulos, Bancada, portar) e a visão 3D inclinada do M2.4 rodando em Three.js (arte ainda em acabamento), além de XP, níveis e cartas de sub-rotina, drones caçadores e combate mais rápido (dash, recuo, hit-stop). Próximo: M2.5 Fundações ([roadmap](https://ettorecsenatore.github.io/recompile/pt-BR/docs/roadmap)). **[▶ Jogue o protótipo](https://ettorecsenatore.github.io/recompile/play/)** (desktop, teclado ou controle): fuja do laboratório como DUSTMITE, sobreviva ao cerco da Compilação e lute pela Subcidade como SCRAPPER · [Leia a documentação](https://ettorecsenatore.github.io/recompile/pt-BR/)

### Rodar o jogo localmente

```bash
cd game
npm ci
npm run dev        # http://localhost:5173
npm test           # testes unitários (Vitest)
npm run build && npm run e2e   # build de produção + teste de fumaça com Playwright
```

Controles: `WASD` move · mouse mira · `LMB` ataca (v1) · `Espaço` dash · `Q` habilidade · segurar `F` hackeia, cata sucata, compila · `Shift` furtivo · `E` módulos/Bancada · `1`–`3` escolhe uma sub-rotina · `Esc` pausa. Controle: analógicos, `RT` ataca, `A` dash, `X` habilidade, `RB` interage, `Y` módulos, `L3` furtivo.

### Documentação

O documento de design completo está num site Docusaurus (inglês + português do Brasil) em
[`website/`](website/).

```bash
cd website
npm ci
npm start                      # inglês, http://localhost:3000/recompile/
npm start -- --locale pt-BR    # português
npm run build                  # build estática dos dois idiomas
```

| Seção | Conteúdo |
|---|---|
| Game Design | Visão, loop principal, recursos, módulos, versões, alinhamento, inimigos, meta-progressão, controles |
| Mundo | História e personagens, zonas, arte e áudio |
| Técnico | Arquitetura, geração procedural, saves, build e deploy |
| Roadmap | Marcos M0–M7 |

![Página de Alinhamento em português](docs/screenshots/alignment-pt.png)

### Licença e contribuições

O código e a documentação são open source sob a [Apache License 2.0](LICENSE). O nome RECOMPILE, o
logo e os nomes dos personagens não estão cobertos por ela (veja o [NOTICE](NOTICE)); os modelos 3D
de terceiros são CC0 (veja o [CREDITS.md](CREDITS.md)). Contribuições são bem-vindas: veja o
[CONTRIBUTING.md](CONTRIBUTING.md), o [SECURITY.md](SECURITY.md) e o [Código de Conduta](CODE_OF_CONDUCT.md).
