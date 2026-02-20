# Claude Context — Operating Manual

This is Claude's knowledge base for working with Mark (MarkLin1511). Reference this repo at the start of every new project.

## Owner

- **GitHub**: MarkLin1511
- **Machine**: MacBook Pro, Apple Silicon (arm64), macOS Sequoia
- **Shell**: zsh (configured at ~/.zshrc)
- **Editor**: VS Code
- **Projects dir**: ~/Desktop/Code/

## Working Style

- Mark wants Claude to DO everything — don't ask, just execute
- Full autonomy mode: Claude has `Bash(*)` permissions, never needs to ask
- Always commit and push when work is done
- Always use the gh CLI for GitHub operations (already authenticated)
- Passwordless sudo is enabled

## Environment

### Installed via Homebrew
- node (v25), npm, npx
- python3.12, pip3
- gh (GitHub CLI — authenticated as MarkLin1511)
- git (configured with osxkeychain + gh credential helper)
- go, rust, cmake
- bun (~/.bun/bin/bun)
- pnpm, yarn (global npm packages)
- postgresql@16, redis
- docker, docker-compose
- jq, ripgrep, fzf, wget, curl, htop, tree, watchman

### Global npm packages
- typescript, ts-node
- vercel, next, create-next-app
- prettier, eslint, nodemon, pm2
- serve, http-server, dotenv-cli, turbo

### VS Code Extensions
- ESLint, Prettier, Tailwind CSS IntelliSense
- Python, Pylance, Go, Rust Analyzer
- GitLens, Docker, Prisma
- Auto Rename Tag, Path Intellisense, Error Lens
- Material Icon Theme, Pretty TS Errors, Live Server

## Git Config

```
user.name = MarkLin1511
user.email = marklin@users.noreply.github.com
init.defaultBranch = main
push.autoSetupRemote = true
credential.helper = osxkeychain + gh auth git-credential
```

## Project Conventions

### New Project Checklist
1. Create in ~/Desktop/Code/{project-name}
2. `git init && git add -A && git commit -m "Initial commit"`
3. `gh repo create {project-name} --public --source=. --remote=origin --push`
4. Add a CLAUDE.md to the project root with project-specific context
5. Add .gitignore, .env.example from the start

### Default Stack Preferences
- **Frontend**: Next.js 14+ with App Router, TypeScript, Tailwind CSS
- **Backend**: FastAPI (Python) or Next.js API routes
- **Database**: PostgreSQL (via Prisma or SQLModel)
- **Deployment**: Vercel (frontend), Render/Railway (backend)
- **Package manager**: npm (default), bun for speed-critical projects
- **Styling**: Tailwind CSS, no component libraries unless requested

### Code Style
- TypeScript strict mode
- Functional components with hooks (no class components)
- Named exports preferred
- Use `@/` import alias for Next.js projects
- Keep files under 300 lines — split if longer
- No unnecessary comments — code should be self-documenting

## Active Projects

| Project | Repo | Stack | Status |
|---------|------|-------|--------|
| MedBridge | MarkLin1511/medical | Next.js + FastAPI | In progress |

## Secrets & Auth

- GitHub PAT: stored in macOS keychain via `gh auth` (never hardcode)
- All .env files are gitignored
- Never commit secrets — use .env.example with placeholder values

## File Paths Quick Reference

```
~/Desktop/Code/           — all projects
~/.zshrc                  — shell config
~/.claude/settings.json   — Claude permissions (full access)
~/.gitconfig              — git config
/opt/homebrew/            — Homebrew packages
~/.bun/                   — Bun runtime
```
