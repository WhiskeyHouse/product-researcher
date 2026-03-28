# Codebase Analysis Reference

How to understand what a product does by reading its code. This phase produces a **Product Profile** that grounds all subsequent research and ideation.

## Step 1: Orientation

Start with the highest-signal files that tell you what the project is:

1. **README.md** — Often the best single source for understanding what the product does, who it's for, and how to use it
2. **Package manifest** — `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Gemfile`, `pom.xml`, etc. Reveals the tech stack, key dependencies, and sometimes project metadata
3. **Top-level directory structure** — `ls` the root. Look for patterns: `src/`, `app/`, `api/`, `lib/`, `cmd/`, `pages/`, `routes/`, `components/`
4. **Configuration files** — `.env.example`, `docker-compose.yml`, CI configs. These reveal infrastructure dependencies, services the app talks to, and deployment patterns

Spend no more than 5 minutes on orientation. You're building a mental map, not reading every file.

## Step 2: Tech Stack Identification

From the package manifest and directory structure, identify:

- **Language(s)**: Primary and secondary
- **Framework(s)**: Web framework, CLI framework, mobile framework
- **Database(s)**: SQL, NoSQL, search engines, caches
- **Key dependencies**: Auth libraries, payment processors, ML frameworks, API clients — these signal core capabilities
- **Infrastructure**: Cloud provider, container orchestration, serverless functions
- **Build tools**: Bundler, compiler, task runner

Record these concisely. The tech stack constrains what's easy to build and what's hard — this matters for effort estimation later.

## Step 3: Feature Surface Mapping

The goal is to catalog what users can actually do with the product. Where to look depends on the product type:

### Web Applications
- **Routes/pages**: Look in `routes/`, `pages/`, `app/` for Next.js/Nuxt/SvelteKit, or route definition files for Express/Django/Rails
- **API endpoints**: Look for route definitions, OpenAPI specs, GraphQL schemas
- **UI components**: Scan `components/` for feature-specific components (not generic UI primitives)
- **Navigation**: Find the nav/sidebar component — it's usually the best map of user-facing features

### CLI Tools
- **Commands**: Look for command definitions — `yargs`, `commander`, `cobra`, `clap`, `click`
- **Subcommands**: Map the command tree
- **Flags and options**: These reveal configuration surface

### Libraries/SDKs
- **Public API**: Look at exported functions/classes, `index.ts`/`__init__.py`/`lib.rs`
- **Documentation**: API reference docs, examples directory
- **Type definitions**: `.d.ts` files, type annotations reveal the interface contract

### Mobile Apps
- **Screens/views**: Look in `screens/`, `views/`, or storyboard files
- **Navigation**: Find the navigation configuration (React Navigation, UIKit storyboards, etc.)
- **Services**: Background services, push notification handlers, deep links

## Step 4: Architecture Patterns

Identify the high-level architecture — this matters for estimating what's easy to add:

- **Monolith vs. microservices**: One deployable or many?
- **Server-rendered vs. SPA vs. SSR**: How is the frontend served?
- **Sync vs. async**: Are there message queues, event buses, background workers?
- **Multi-tenant vs. single-tenant**: How is user/org isolation handled?
- **Plugin/extension system**: Can users or developers extend the product?

## Step 5: Product Profile

Synthesize your findings into a concise profile:

```markdown
## Product Profile: [Name]

**Category**: [e.g., Project management tool, API gateway, Design system framework]
**Target users**: [e.g., Frontend developers, Small business owners, DevOps teams]
**Core value prop**: [One sentence — what problem does this solve?]

### Tech Stack
- Languages: [...]
- Frameworks: [...]
- Database: [...]
- Key integrations: [...]

### Feature Surface
- [Feature area 1]: [Brief description of what users can do]
- [Feature area 2]: [...]
- [Feature area 3]: [...]
- [...]

### Architecture Notes
- [Pattern]: [Implication for future development]
- [Constraint]: [What this makes hard]
- [Strength]: [What this makes easy]

### Observations
- [Anything notable — technical debt signals, impressive engineering, unusual patterns]
```

## Tips

- **Don't read everything.** You're building a product-level understanding, not doing a code review. Skim broadly, dive deep only where needed.
- **Tests are documentation.** Test files often describe expected behavior more clearly than the code itself. Scan test directories for feature coverage.
- **Git history tells a story.** `git log --oneline -20` shows recent development focus. `git log --oneline --since="3 months ago" | head -30` shows recent priorities.
- **Comments and TODOs are gold.** `grep -r "TODO\|FIXME\|HACK\|XXX" --include="*.{ts,js,py,go,rs}" | head -20` reveals known issues and planned work.
- **Don't confuse infrastructure with features.** Auth, logging, error handling, and CI/CD are important but they're not user-facing features. Focus on what end users interact with.
