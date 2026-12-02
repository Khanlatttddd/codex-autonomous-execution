# Autonomous Execution for Codex

A Codex skill for carrying implementation and maintenance tasks through verification with minimal interruption. It keeps work within the user's requested scope, resolves routine choices from context, and asks only when a missing decision blocks correct work or an action needs authorization.

## Install from this local copy

Run a command below from this directory. It copies the skill into Codex's user skills folder. Codex reads SKILL.md from the skill folder.

### macOS and Linux

~~~sh
target="$HOME/.agents/skills/autonomous-execution"
mkdir -p "$target"
cp SKILL.md README.md LICENSE "$target/"
~~~

### Windows PowerShell

~~~powershell
$target = Join-Path $HOME ".agents/skills/autonomous-execution"
New-Item -ItemType Directory -Force -Path $target | Out-Null
Copy-Item SKILL.md, README.md, LICENSE -Destination $target -Force
~~~

For a project-only installation, copy these files into **.agents/skills/autonomous-execution** in that project. Codex detects new skills automatically; restart Codex if the skill does not appear. See the [Codex skills guide](https://developers.openai.com/codex/skills/) for current details.

## Install after GitHub publication

In Codex, ask the built-in $skill-installer to install this skill from its GitHub repository. For a manual install, replace OWNER with the GitHub account or organization that hosts this repository:

~~~sh
git clone https://github.com/OWNER/codex-autonomous-execution.git "$HOME/.agents/skills/autonomous-execution"
~~~

## License

MIT. See [LICENSE](LICENSE).

