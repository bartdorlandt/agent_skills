# Claude Skills

A collection of custom Claude Code skills.

## Development

- **commit-message-writer** — Generates structured commit messages following the Conventional Commits standard. Triggers on "write a commit message", "commit my changes", or any request to describe staged changes for version control.

  ```
  npx skills@latest add bartdorlandt/agent_skills/commit-message-writer
  ```

- **setup-pre-commit** — Set up Husky pre-commit hooks with lint-staged (Prettier), type checking, and tests in the current repo.

  ```
  npx skills@latest add bartdorlandt/agent_skills/setup-pre-commit
  ```

- **git-guardrails-claude-code** — Set up Claude Code hooks to block dangerous git commands (push, reset --hard, clean, branch -D, etc.) before they execute.

  ```
  npx skills@latest add bartdorlandt/agent_skills/git-guardrails-claude-code
  ```

- **improve-codebase-architecture** — Explore a codebase for architectural improvement opportunities, focusing on making it more testable by deepening shallow modules.

  ```
  npx skills@latest add bartdorlandt/agent_skills/improve-codebase-architecture
  ```

## Planning & Design

- **grill-me** — Interview the user relentlessly about a plan or design until reaching shared understanding, resolving each branch of the decision tree.

  ```
  npx skills@latest add bartdorlandt/agent_skills/grill-me
  ```

- **write-a-skill** — Create new agent skills with proper structure, progressive disclosure, and bundled resources.

  ```
  npx skills@latest add bartdorlandt/agent_skills/write-a-skill
  ```

## Communication

- **caveman** — Ultra-compressed communication mode. Cuts token usage ~75% by dropping filler, articles, and pleasantries while keeping full technical accuracy.

  ```
  npx skills@latest add bartdorlandt/agent_skills/caveman
  ```

- **zoom-out** — Tell the agent to zoom out and give broader context or a higher-level perspective on the current code or problem.

  ```
  npx skills@latest add bartdorlandt/agent_skills/zoom-out
  ```
