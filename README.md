# Layui 2.x Agent Skill

Generate correct, idiomatic [Layui 2.x](https://layui.dev) code with ES5 conventions, proper module system usage, and correct component APIs.

## Features

- **21 modules** fully covered: table, form, layer, laydate, tree, dropdown, upload, util, treeTable, tabs, colorpicker, carousel, slider, rate, transfer, flow, laypage, laytpl, lay, element, i18n
- **Zero API errors** — every signature verified against source code
- **Multi-round validated** — 2 rounds × 84 code generation tests
- **ES5 compliance** — ensures IE9+ compatibility
- **Anti-pattern prevention** — 10+ common mistakes with corrections

## Installation

```bash
npx skills add layui-skills/layui-2x-skill
```

## Usage

Once installed, this skill automatically guides code generation for Layui 2.x:

- ✓ Correct `layui.use()` dependency declarations
- ✓ Proper ES5 syntax (`var`, `function`, `'use strict'`)
- ✓ Correct API names and callback signatures
- ✓ jQuery event binding (not native DOM)
- ✓ Layui conventions (2D `cols` arrays, `form.render()` calls, etc.)

## Structure

```
layui-2x/
├── SKILL.md                    # Core rules and usage
├── references/                 # Module API references (21 files)
├── assets/
│   └── dependency-graph.md     # Module dependency & error index
├── LICENSE
└── README.md
```

## Compatibility

- Layui 2.x (v2.10+)
- Works with Claude Code, Cursor, GitHub Copilot, Codex, and 40+ other agents

## License

[MIT](LICENSE)
