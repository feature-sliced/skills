# Feature-Sliced Design: Agent Skills

[Feature-Sliced Design (FSD)](https://fsd.how/docs/get-started/overview/) is a **frontend architecture methodology** for organizing code by business domain and feature. It defines which modules can depend on one another.

This repository provides [`feature-sliced-design`](./feature-sliced-design/SKILL.md), the official FSD skill for AI coding agents. It helps agents apply **FSD v2.1** when structuring projects, deciding where to implement new features, and refactoring existing code.

## Installation

Run the following command from your project directory.

```sh
npx skills add feature-sliced/skills
```

After installation, try this prompt with your coding agent.

> How would you organize this project using FSD? Pick a few files, compare their current paths with the paths you'd recommend, and explain each choice.

## Key features

| Task | How the agent helps |
| --- | --- |
| Project structure | Suggests a folder structure based on the screens you need and how your framework handles routing. |
| Feature development | Shows how to organize and connect UI components, state management logic, and API requests. |
| Refactoring | Identifies which business rules to share across pages and which logic to keep local. |
| Migration | Guides you through adopting FSD incrementally or migrating from FSD v2.0 to v2.1. |

## Core concepts

FSD organizes code into layers, slices, and segments.

For example, a form used only on the profile page can live in `pages/profile/ui/ProfileForm.tsx`.

| Concept | Path | Role |
| --- | --- | --- |
| Layer | `pages/` | Defines what the code is responsible for and which layers it can depend on. The `pages` layer contains the code for individual screens. |
| Slice | `profile/` | Groups related code by feature or business domain. In this example, the profile page is a single slice. |
| Segment | `ui/` | Groups code by technical purpose. The `ui` segment contains components and styles. |

The form's validation logic can live in `pages/profile/model/`, and the request that saves the profile can live in `pages/profile/api/`. When you add a new field, you can find all the relevant code in `pages/profile/`.

## Code placement

FSD v2.1 recommends a [pages-first approach](https://fsd.how/docs/guides/migration/from-v2-0/). Most projects can start with three layers.

- `app/` contains application initialization, routing, and global configuration.
- `pages/` contains the UI, state, API requests, and business logic for each page.
- `shared/` contains code that doesn't depend on domain-specific rules, such as reusable buttons, date formatters, and API clients.

## Usage examples

### Starting a new project

> I'm building a login page and a profile page with the Next.js App Router. Suggest a minimal FSD folder structure and show me how to connect the route files to the FSD pages with code examples.

### Deciding what to share across pages

> The “On sale” badge looks different on the product page and in search results. Both pages must hide it for out-of-stock items. Which code should they share, and what should stay on each page?

[See how the folder structure evolves in the shop example](./feature-sliced-design/references/growth-walkthrough.md)

### Adopting FSD in an existing project

> My project uses `components`, `hooks`, and `services` folders. I want to adopt FSD one page at a time, starting with the profile page, while keeping the current routing setup. Which files should I move now, which should I leave in place, and why?

## Skill structure

The agent starts with the core rules in [SKILL.md](./feature-sliced-design/SKILL.md) and loads only the guides relevant to the task.

| Guide | Topics |
| --- | --- |
| [Layers and slices](./feature-sliced-design/references/layer-structure.md) | Folder structure by layer, slice groups, and page layouts |
| [Project growth](./feature-sliced-design/references/growth-walkthrough.md) | When to extract code as a project grows |
| [Domain models](./feature-sliced-design/references/excessive-entities.md) | When to use the Entities layer and when to keep logic in a page |
| [Dependencies between slices](./feature-sliced-design/references/cross-import-patterns.md) | How to resolve cross-imports and when to use `@x` |
| [Static assets](./feature-sliced-design/references/asset-handling.md) | Where to put images, icons, fonts, and PDFs |
| [Frameworks and build tools](./feature-sliced-design/references/framework-integration.md) | Next.js, React Router, Nuxt, Vite, and Astro |
| [Authentication and API requests](./feature-sliced-design/references/auth-and-api.md) | Login, sessions, request functions, and response types |
| [State management](./feature-sliced-design/references/state-management.md) | Redux and TanStack Query |
| [Migration](./feature-sliced-design/references/migration-guide.md) | Adopting FSD in an existing project and upgrading from v2.0 to v2.1 |

### How the skill relates to the official documentation

The skill follows the [official FSD documentation](https://fsd.how/) and guidance from the maintainers. When official guides disagree, the relevant section states which recommendation the skill follows. If an integration guide is out of date, the framework's own documentation takes precedence.

## Contributing

Before opening a pull request, run the validator from the repository root.

```sh
node .github/scripts/validate-skills.mjs
```

The validator checks skill metadata, body length, cross-references between guides, and the format of evaluation cases.

<details>
<summary>Testing the validator and evaluating agent responses</summary>

To test the validator itself, run the following command.

```sh
node --test .github/scripts/validate-skills.test.mjs
```

CI checks the format of the [evaluation cases](./feature-sliced-design/evals/evals.json). To evaluate response quality, set an OpenAI-compatible API key and run the following command. Use `--target` for the model you want to evaluate and `--judge` for the model that grades its responses.

```sh
npx agent-skills-eval . --target <model> --judge <model> --baseline
```

See the [evaluation guide](./feature-sliced-design/evals/README.md) for instructions on grading responses manually and adding new cases.

</details>

## Resources

- [Official FSD documentation](https://fsd.how/)
- [Steiger, the official FSD linter](https://github.com/feature-sliced/steiger)
- [View the skill on skills.sh](https://skills.sh/feature-sliced/skills/feature-sliced-design)

## License

MIT