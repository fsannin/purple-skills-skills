# purple-skills-skills

Minha biblioteca de **skills para agentes de IA** (Claude Code, Cursor, etc.) + uma cópia do código do **[Purple Skills](https://github.com/patrickbrandao/purple-skills)**, o servidor que uso para hospedá-las e servi-las via MCP.

- `skills/` — as 74 skills, cada uma em `skills/<slug>/SKILL.md` (+ arquivos auxiliares)
- `purple-skills/` — cópia do código do Purple Skills (MIT, © Patrick Brandão — veja `purple-skills/LICENSE`)

> **Projeto oficial:** https://github.com/patrickbrandao/purple-skills — prefira sempre clonar de lá para ter a versão mais nova.

## Usar as skills sem servidor

Copie a pasta da skill para o diretório de skills do seu agente:

```bash
git clone https://github.com/fsannin/purple-skills-skills
cp -r purple-skills-skills/skills/systematic-debugging ~/.claude/skills/
```

## Instalar o Purple Skills (passo a passo)

Pré-requisitos: Docker + Docker Compose, Git e `openssl`.

1. **Baixe o projeto oficial**
   ```bash
   git clone https://github.com/patrickbrandao/purple-skills
   cd purple-skills
   ```
   (ou use a cópia em `purple-skills/` deste repo)
2. **Configure o `.env`**
   ```bash
   cp .env.example .env
   ```
   Troque **todos** os `CHANGE_ME` (`POSTGRES_PASSWORD`, `ADMIN_PASSWORD`, `ADMIN_SESSION_SECRET`, `MCP_ADMIN_TOKEN`). Gere cada um com `openssl rand -hex 32`.
3. **Crie o banco e suba os serviços**
   ```bash
   docker compose run --rm migrate
   docker compose up -d
   docker compose run --rm seed   # opcional: skills de exemplo
   ```
4. **Acesse**
   - Site: http://localhost:3000
   - Painel admin: http://localhost:3001 (a `ADMIN_PASSWORD` cria o admin no 1º acesso)
   - MCP público: http://localhost:3002/mcp
   - MCP admin: http://localhost:3003/mcp
5. **Importe as skills**: no painel, faça upload do `.zip` de cada pasta de `skills/` (ou use o MCP admin).
6. **Publique num MCP**: em *Servidores MCP*, vincule as skills (ou um catálogo) ao seu MCP virtual e, se for fechado, emita uma chave `psv_…`.
7. **Conecte no Claude Code**
   ```bash
   claude mcp add --transport http purple-skills https://SEU-DOMINIO/mcp --scope user --header "Authorization: Bearer psv_SUA_CHAVE"
   ```

Para produção (HTTPS com Traefik, imagens no Docker Hub, busca semântica), siga o README oficial.

## Skills

| Skill | Descrição |
|---|---|
| [`animate-expo`](skills/animate-expo/SKILL.md) | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate,  |
| [`animate`](skills/animate/SKILL.md) | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what |
| [`animation-vocabulary`](skills/animation-vocabulary/SKILL.md) | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a pop |
| [`apple-design`](skills/apple-design/SKILL.md) | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, s |
| [`ask-sonner`](skills/ask-sonner/SKILL.md) | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updat |
| [`audit`](skills/audit/SKILL.md) | a user-authored audit skill |
| [`blender-product-polish`](skills/blender-product-polish/SKILL.md) | Import a 3D model (GLB/GLTF) into Blender and apply a sleek, glossy product-shot finish with studio lighting. Trigger when asked to polish a |
| [`blender-threejs-export`](skills/blender-threejs-export/SKILL.md) | Export the current Blender scene as a GLB and generate a ready-to-use Three.js HTML viewer with orbit controls, lighting, and auto-rotation. |
| [`blender-toolkit`](skills/blender-toolkit/SKILL.md) | Automate Blender tasks like creating 3D shapes, managing materials, and retargeting Mixamo animations with real-time control. |
| [`brainstorming`](skills/brainstorming/SKILL.md) | You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores u |
| [`brandkit`](skills/brandkit/SKILL.md) | Premium brand-kit image generation skill for creating high-end brand-guidelines boards, logo systems, identity decks, and visual-world prese |
| [`clone-website`](skills/clone-website/SKILL.md) | Reverse-engineer and clone one or more websites in one shot — extracts assets, CSS, and content section-by-section and proactively dispatc |
| [`codemakers-design`](skills/codemakers-design/SKILL.md) | CodeMakers-Design, da Code Makers: cria, implementa e refina interfaces front-end com direção visual autoral, UX, responsividade, acessibi |
| [`crane-shot`](skills/crane-shot/SKILL.md) | Camera starts low and rises up to reveal the full product. Great for dramatic product reveals on a pedestal. |
| [`design-taste-frontend-v1`](skills/design-taste-frontend-v1/SKILL.md) | The original v1 taste-skill, preserved for projects depending on its exact behavior. The current default is `design-taste-frontend` (v2 expe |
| [`design-taste-frontend`](skills/design-taste-frontend/SKILL.md) | Anti-slop frontend skill for landing pages, portfolios, and redesigns. The agent reads the brief, infers the right design direction, and shi |
| [`diagnosing-superpowers`](skills/diagnosing-superpowers/SKILL.md) | Use when a superpowers session went wrong and your human partner wants to know why — repeated work, ignored plans, stumbles, poor results, |
| [`dispatching-parallel-agents`](skills/dispatching-parallel-agents/SKILL.md) | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies |
| [`dolly-rotate`](skills/dolly-rotate/SKILL.md) | Camera moves forward while rotating around the product. More dynamic than a straight zoom. |
| [`dynamic-full-loop`](skills/dynamic-full-loop/SKILL.md) | Dynamic camera loop with speed ramping - slow reveals on each face, fast whips between. Shows all sides including top and bottom. |
| [`emil-design-eng`](skills/emil-design-eng/SKILL.md) | This skill encodes Emil Kowalski's philosophy on UI polish, component design, animation decisions, and the invisible details that make softw |
| [`executing-plans`](skills/executing-plans/SKILL.md) | Use when executing an implementation plan in the current session as the implementer yourself — your human partner chose inline execution,  |
| [`find-animation-opportunities`](skills/find-animation-opportunities/SKILL.md) | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. Read-only; it proposes motion with e |
| [`finishing-a-development-branch`](skills/finishing-a-development-branch/SKILL.md) | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work |
| [`full-output-enforcement`](skills/full-output-enforcement/SKILL.md) | Overrides default LLM truncation behavior. Enforces complete code generation, bans placeholder patterns, and handles token-limit splits clea |
| [`gpt-taste`](skills/gpt-taste/SKILL.md) | Elite UX/UI & Advanced GSAP Motion Engineer. Enforces Python-driven true randomization for layout variance, strict AIDA page structure, wide |
| [`grill-me`](skills/grill-me/SKILL.md) | Stress-test a user's plan or design through a rigorous decision-tree interview. Use when the user asks to be grilled, wants a plan challenge |
| [`high-end-visual-design`](skills/high-end-visual-design/SKILL.md) | Teaches the AI to design like a high-end agency. Defines the exact fonts, spacing, shadows, card structures, and animations that make a webs |
| [`image-to-3d`](skills/image-to-3d/SKILL.md) | Convert a photo into a 3D model using Meshy API and import it into Blender via MCP. |
| [`image-to-code`](skills/image-to-code/SKILL.md) | Elite website image-to-code skill for Codex. For visually important web tasks, it must first generate the design image(s) itself, deeply ana |
| [`imagegen-frontend-mobile`](skills/imagegen-frontend-mobile/SKILL.md) | Elite mobile app image-generation skill for creating premium, app-native screen concepts and flows. Designed for iOS, Android, and cross-pla |
| [`imagegen-frontend-web`](skills/imagegen-frontend-web/SKILL.md) | Elite frontend image-direction skill for generating premium, conversion-aware website design references. CRITICAL OUTPUT RULE — generate O |
| [`impeccable-2`](skills/impeccable-2/SKILL.md) | fixture |
| [`impeccable-3`](skills/impeccable-3/SKILL.md) | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, e |
| [`impeccable-4`](skills/impeccable-4/SKILL.md) | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, e |
| [`impeccable-5`](skills/impeccable-5/SKILL.md) | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, e |
| [`impeccable-6`](skills/impeccable-6/SKILL.md) | Use when the user wants to design, redesign, shape, critique, audit, polish, clarify, distill, harden, optimize, adapt, animate, colorize, e |
| [`impeccable`](skills/impeccable/SKILL.md) | fixture |
| [`improve-animations`](skills/improve-animations/SKILL.md) | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation |
| [`industrial-brutalist-ui`](skills/industrial-brutalist-ui/SKILL.md) | Raw mechanical interfaces fusing Swiss typographic print with military terminal aesthetics. Rigid grids, extreme type scale contrast, utilit |
| [`minimalist-ui`](skills/minimalist-ui/SKILL.md) | Clean editorial-style interfaces. Warm monochrome palette, typographic contrast, flat bento grids, muted pastels. No gradients, no heavy sha |
| [`mobile-native`](skills/mobile-native/SKILL.md) | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels  |
| [`multi-image-to-3d`](skills/multi-image-to-3d/SKILL.md) | Convert multiple photos (1-4 angles) of the same object into a high-accuracy 3D model using Meshy API and import into Blender. |
| [`perfect-loop`](skills/perfect-loop/SKILL.md) | Seamless looping 360-degree turntable. First and last frames match perfectly for infinite loop playback. |
| [`pick-ui-library`](skills/pick-ui-library/SKILL.md) | Pick the right library for a given frontend task from a curated, opinionated list — numbers, OTP inputs, charts, command menus, virtualiza |
| [`polyhaven-hdri-showcase`](skills/polyhaven-hdri-showcase/SKILL.md) | Render the same product across multiple HDRI environments and output a comparison grid. Trigger when asked to compare lighting setups, test  |
| [`polyhaven-material-swap`](skills/polyhaven-material-swap/SKILL.md) | Cycle through multiple PolyHaven materials on a product and render each variant. Great for showing color/finish options. Trigger when asked  |
| [`polyhaven-scene-builder`](skills/polyhaven-scene-builder/SKILL.md) | Build complete product scenes using PolyHaven assets — HDRI environment, textured ground/pedestal, and optional props from the 3D model li |
| [`polyhaven-studio-setup`](skills/polyhaven-studio-setup/SKILL.md) | Set up a professional product photography studio in Blender using PolyHaven HDRIs and PBR ground materials. Trigger when asked to create a s |
| [`polyhaven-texture-apply`](skills/polyhaven-texture-apply/SKILL.md) | Apply realistic PBR textures from PolyHaven to any Blender object. Supports metals, wood, concrete, fabric, and more. Trigger when asked to  |
| [`prototype`](skills/prototype/SKILL.md) | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live an |
| [`receiving-code-review`](skills/receiving-code-review/SKILL.md) | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or technically questionable - |
| [`redesign-existing-projects`](skills/redesign-existing-projects/SKILL.md) | Upgrades existing websites and apps to premium quality. Audits current design, identifies generic AI patterns, and applies high-end design s |
| [`requesting-code-review`](skills/requesting-code-review/SKILL.md) | Use when completing tasks, implementing major features, or before merging to verify work meets requirements |
| [`reverse-engineer-anything`](skills/reverse-engineer-anything/SKILL.md) | Reverse engineer native, managed, Electron/JavaScript, packaged, and browser applications with REA. Use shipped-artifact or requested runtim |
| [`review-animations`](skills/review-animations/SKILL.md) | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. Default to flagging;  |
| [`security-audit`](skills/security-audit/SKILL.md) | Security guidance and vulnerability review for codebases, APIs, services, CLI tools, libraries, and daemons. Use for security questions, foc |
| [`semgrep`](skills/semgrep/SKILL.md) | Run Semgrep static analysis scans and create custom detection rules. Use when asked to scan code with Semgrep, find security vulnerabilities |
| [`slow-zoom`](skills/slow-zoom/SKILL.md) | Cinematic slow push-in zoom toward a hero detail on the product. Creates a reveal effect. |
| [`stitch-design-taste`](skills/stitch-design-taste/SKILL.md) | Semantic Design System Skill for Google Stitch. Generates agent-friendly DESIGN.md files that enforce premium, anti-generic UI standards — |
| [`subagent-driven-development`](skills/subagent-driven-development/SKILL.md) | Use when executing implementation plans with independent tasks in the current session |
| [`systematic-debugging`](skills/systematic-debugging/SKILL.md) | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes |
| [`test-driven-development`](skills/test-driven-development/SKILL.md) | Use when implementing any feature or bugfix, before writing implementation code |
| [`turntable`](skills/turntable/SKILL.md) | 360-degree turntable camera orbit around a 3D product. Classic product showcase animation. |
| [`uicopy`](skills/uicopy/SKILL.md) | Reduz textos excessivos e padrões de UI com aparência “AI-generated”, priorizando interfaces concisas, funcionais e com densidade seme |
| [`unslop`](skills/unslop/SKILL.md) | Turns vibecoded, AI-looking UI into a designed interface with its own character. Finds a direction from the product itself, then fixes spaci |
| [`using-git-worktrees`](skills/using-git-worktrees/SKILL.md) | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - ensures an isolated wo |
| [`using-superpowers`](skills/using-superpowers/SKILL.md) | Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarif |
| [`verification-before-completion`](skills/verification-before-completion/SKILL.md) | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verification commands and  |
| [`web-design-guidelines`](skills/web-design-guidelines/SKILL.md) | Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX" |
| [`website-standard-files`](skills/website-standard-files/SKILL.md) | Referência dos arquivos-padrão que sites publicam para robôs, navegadores, apps, anúncios e agentes de IA — robots.txt, sitemap.xml, l |
| [`write-swift`](skills/write-swift/SKILL.md) | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor |
| [`writing-plans`](skills/writing-plans/SKILL.md) | Use when you have a spec or requirements for a multi-step task, before touching code |
| [`writing-skills`](skills/writing-skills/SKILL.md) | Use when creating new skills, editing existing skills, or verifying skills work before deployment |

## Créditos e licenças

As skills foram reunidas de vários autores (ex.: [obra/superpowers](https://github.com/obra/superpowers), [pbakaus/impeccable](https://github.com/pbakaus/impeccable), [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills), [trailofbits](https://github.com/trailofbits/skills), Emil Kowalski / [animations.dev](https://animations.dev)). Os direitos pertencem aos respectivos autores. Se você é autor e quer a remoção de algo, abra uma issue.
