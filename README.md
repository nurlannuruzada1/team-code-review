# team-code-review

A [Claude Code](https://claude.com/claude-code) skill for code review in any project.

- Reads the repository the first time and saves notes in `.code-review/project-context.md`
- Checks security, leaks, reuse, SOLID and more by reading code, without manual testing
- Writes a short, plain list of fixes for the developer

## Install

```bash
git clone https://github.com/nurlannuruzada1/team-code-review.git
mkdir -p ~/.claude/skills
cp -R team-code-review/skills/team-code-review ~/.claude/skills/
```

For one project only, copy the folder into `<project>/.claude/skills/` instead.

## Use

Open Claude Code inside your project and type:

```
/team-code-review <PR number, branch or ticket>
```

The first review in a project takes longer because it learns the codebase.

## Needs

- `git`
- Optional: [GitHub CLI](https://cli.github.com/) signed in, for pull request comments
- Optional: a Linear, Jira or GitHub Issues connection, for ticket comments

## Update

```bash
cd team-code-review && git pull
cp -R skills/team-code-review ~/.claude/skills/
```
