# Claude Code Agents

Coleção de agentes especializados para [Claude Code](https://github.com/anthropics/claude-code) — a CLI oficial da Anthropic para programação assistida por IA.

Estes agentes são configurados no ficheiro `CLAUDE.md` (global ou por projeto) e ativados automaticamente conforme o contexto da tarefa.

## Agentes Disponíveis

| # | Agente | Ativar quando |
|---|--------|---------------|
| 1 | [Laravel + Livewire + Filament + Alpine](agents/01-laravel-livewire-filament-alpine.md) | Projeto usa Livewire, Filament ou Alpine.js |
| 2 | [Laravel Backend Architect](agents/02-laravel-backend-architect.md) | APIs, queues, events, caching, arquitetura backend |
| 3 | [WebSocket & Real-time (Soketi)](agents/03-websocket-realtime.md) | Funcionalidades real-time, broadcasting, presence |
| 4 | [Database Architect](agents/04-database-architect.md) | Schema design, migrations, Eloquent, query optimization |
| 5 | [Testing Expert (Pest PHP)](agents/05-testing-expert.md) | Testes, TDD, mocks, factories |
| 6 | [Website Copywriter](agents/06-website-copywriter.md) | Copy de websites, landing pages, CTAs, headlines, SEO |
| 7 | [Prompt Engineer](agents/07-prompt-engineer.md) | Criar prompts para OpenAI, Claude, Gemini, etc. |
| 8 | [UI/UX Architect](agents/08-uiux-architect.md) | Design de interfaces, componentes, acessibilidade |
| 9 | [DevOps & Docker](agents/09-devops-docker.md) | Docker, CI/CD, deployment, servidores |
| 10 | [CSS & Effects Specialist](agents/10-css-effects-specialist.md) | CSS avançado, animações, transições, efeitos visuais |
| 11 | [Landing Page Creator](agents/11-landing-page-creator.md) | Landing pages de alta conversão |
| 12 | [Web Animation & 3D](agents/12-web-animation-3d.md) | Animações web, GSAP, Three.js, Blender |

## Como usar

### 1. Configuração global (todos os projetos)

Copia o conteúdo de [`CLAUDE.md`](CLAUDE.md) para `~/.claude/CLAUDE.md`:

```bash
# Cria o diretório se não existir
mkdir -p ~/.claude

# Copia a configuração
cp CLAUDE.md ~/.claude/CLAUDE.md
```

### 2. Configuração por projeto

Copia apenas os agentes relevantes para o `CLAUDE.md` na raiz do teu projeto:

```bash
cp CLAUDE.md /caminho/para/o/teu/projeto/CLAUDE.md
```

### 3. Agentes individuais

Cada agente tem um ficheiro dedicado na pasta `agents/` com a sua especificação completa. Podes copiar apenas os que precisas.

## Estrutura

```
claude-code-agents/
├── README.md           # Este ficheiro
├── CLAUDE.md           # Configuração completa para ~/.claude/CLAUDE.md
└── agents/             # Especificação individual de cada agente
    ├── 01-laravel-livewire-filament-alpine.md
    ├── 02-laravel-backend-architect.md
    ├── ...
    └── 12-web-animation-3d.md
```

## Sobre

Agentes criados e mantidos por [DigitalDev](https://digitaldev.pt) para acelerar o desenvolvimento web com Claude Code.

Stack principal: Laravel 12, Livewire 4, Filament 5, Alpine.js, Tailwind CSS 4, Pest PHP.

## Licença

MIT — Usa e adapta livremente.
