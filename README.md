<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dockazor/.github/main/profile/assets/dockazor-wordmark-dark.svg">
  <img src="https://raw.githubusercontent.com/dockazor/.github/main/profile/assets/dockazor-wordmark-light.svg" alt="Dockazor" height="44">
</picture>

# Dockazor

**Run coding agents in parallel on your Mac, one git worktree each.**

[![Website](https://img.shields.io/badge/dockazor.com-000000?style=flat-square&logo=safari&logoColor=white)](https://www.dockazor.com)
[![Download for Mac](https://img.shields.io/badge/Download%20for%20Mac-e2540f?style=flat-square&logo=apple&logoColor=white)](https://www.dockazor.com/download/)
[![Release](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fdownload.dockazor.com%2Fmac%2Fbeta-mac.yml&query=%24.version&label=release&color=1d1d1f&style=flat-square)](https://www.dockazor.com/changelog/)
[![Homebrew](https://img.shields.io/badge/Homebrew-dockazor%2Ftap-FBB040?style=flat-square&logo=homebrew&logoColor=white)](https://github.com/dockazor/homebrew-tap)
[![macOS](https://img.shields.io/badge/macOS-14.4%2B-000000?style=flat-square&logo=macos&logoColor=white)](https://www.dockazor.com/download/)
[![Apple silicon](https://img.shields.io/badge/Apple%20silicon-only-555555?style=flat-square)](https://www.dockazor.com/download/)
[![Free](https://img.shields.io/badge/free-no%20sign--up-1f7a4d?style=flat-square)](https://www.dockazor.com/download/)
[![Telemetry](https://img.shields.io/badge/telemetry-none-1f7a4d?style=flat-square)](https://www.dockazor.com/network/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dockazor/.github/main/profile/assets/dockazor-window-dark.png">
  <img src="https://raw.githubusercontent.com/dockazor/.github/main/profile/assets/dockazor-window-light.png" alt="The Dockazor window: projects and worktrees in the sidebar, a Claude Code chat in the middle, and the New Chat menu offering Claude Code, Codex, Gemini CLI, OpenCode and Cursor Agent." width="100%">
</picture>

---

## Install

```sh
brew tap dockazor/tap && brew trust dockazor/tap && brew install --cask dockazor
```

Or [download the dmg](https://www.dockazor.com/download/). Open it, drag Dockazor to Applications, and add your first project. There is no sign-up.

**It needs** a Mac with Apple silicon, macOS 14.4 or later, git 2.45 or later, and an agent's CLI, signed in. Docker Desktop or OrbStack only if you want a devcontainer.

---

## What it does

Each change gets its own git worktree and branch. An agent works there, you read what it changed, and one merge lands it.

Dockazor starts each agent's own CLI in a terminal. It never calls a model API itself, so your sign-in, your config and your limits stay yours.

- **One notification when an agent needs you.** None while its subagents run, none for the chat you are looking at. The Dock icon counts the chats that wait.
- **Conflicts found before the merge.** Two worktrees that change the same lines are marked in the sidebar before either is merged.
- **Review in three places.** Changes, Files and Preview each take a comment, and your comments go back to the agent.
- **Merge without a pull request.** One commit under your name with the agent as co-author, or its commits kept, after your checks pass. Any git host, or none.
- **Agents stay inside.** They run on your Mac or in the project's devcontainer, where SSH keys, git credentials and the Keychain stay out of reach.
- **Multiple accounts.** Work and personal accounts per agent, with the usage limit in the toolbar.

---

## Every agent's own CLI

Every agent gets a chat in a worktree, review, Preview, conflicts and merge. The table shows what differs.

| Agent | Needs you | Resumes | Accounts | Usage limit |
|---|---|---|---|---|
| [Claude Code](https://www.dockazor.com/agents/claude-code/) | Yes | Yes | Yes | Yes |
| [Codex](https://www.dockazor.com/agents/codex/) | Yes | Yes | Yes | Yes |
| [OpenCode](https://www.dockazor.com/agents/opencode/) | Yes | Yes | Yes | Tokens and cost per chat |
| [Cursor Agent](https://www.dockazor.com/agents/cursor-agent/) | At the end of a turn | — | In a devcontainer | Opt-in |
| [Gemini CLI](https://www.dockazor.com/agents/gemini-cli/) | Yes | Yes | Yes | Opt-in |
| [An agent you add](https://www.dockazor.com/agents/any-cli/) | No | No | No | No |

Six on the list. If yours isn't, it has a command: Settings › Agents › Add Agent takes a name and a command.

---

## tmux and worktrees by hand, and Dockazor

| | tmux + worktrees | Dockazor |
|---|---|---|
| Seeing which agent waits | Not shown; you write hooks to see it | A sidebar mark and one notification |
| Conflicts between worktrees | No warning from git | Marked in the sidebar before merge |
| New worktree setup | No .env, no node_modules; script it | Your setup command runs in each new worktree |
| Dev server ports | Collide on defaults unless you assign them | Reads each server's port; Preview shows the page |
| Cleanup after a merge | Worktree, branch and window, by hand | Archive removes the worktree and its branch |

More comparisons, tool by tool: [dockazor.com/compare](https://www.dockazor.com/compare/).

---

## What stays yours

- **No sign-up.** No login wall and no GitHub app to authorize.
- **Nothing sent to us but update checks.** The app contacts us only to check for a new version, and you can turn that off. Everything that leaves your Mac is listed at [dockazor.com/network](https://www.dockazor.com/network/).
- **Any remote, or none.** Plain git to wherever origin is hosted. With no origin, a merge stays local.
- **Plain git if you stop.** Worktrees and branches stay usable with git alone.

> [!NOTE]
> The source is not published. Your work never depends on it: worktrees and branches are plain git and the agents are their own CLIs, so the copy you have keeps working whatever happens to us. Dockazor is built on Electron, and is Mac-only for now.

---

## Guides

Each one gives the way to do it by hand first, then with Dockazor.

- [Run coding agents in parallel with git worktrees](https://www.dockazor.com/guides/run-coding-agents-in-parallel/)
- [Catch merge conflicts between parallel agents early](https://www.dockazor.com/guides/merge-conflicts-between-agents/)
- [Review what your agents changed before it reaches main](https://www.dockazor.com/guides/review-agent-changes-before-main/)
- [Know when a coding agent needs you](https://www.dockazor.com/guides/coding-agent-notifications/)
- [Run coding agents in your devcontainer](https://www.dockazor.com/guides/coding-agents-in-a-devcontainer/)
- [Dependencies and ports in every worktree](https://www.dockazor.com/guides/git-worktree-dependencies-and-ports/)
- [Use multiple accounts per agent, work and personal](https://www.dockazor.com/guides/multiple-accounts-and-usage-limits/)
- [One agent is down: keep working in the same worktree](https://www.dockazor.com/guides/keep-working-when-an-agent-is-down/)

---

## The story

Dockazor starts at 2. We built Dockazor 1 and used it to build the basics of Dockazor 2. Then we did our own work in Dockazor 2, on Dockazor and on our other products, [Segmio](https://github.com/Segmio) and [FinancialAha](https://financialaha.com), and kept refining it until its first public release.

We built it for ourselves and for everyone who needs a good app for coding with agents in parallel.

---

## Built by

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/diananeculai">
        <img src="https://github.com/diananeculai.png" width="80px" alt="Diana Neculai"/><br/>
        <sub><b>Diana Neculai</b></sub>
      </a><br/>
      <sub>Co-Founder</sub>
    </td>
    <td align="center">
      <a href="https://github.com/stefanneculai">
        <img src="https://github.com/stefanneculai.png" width="80px" alt="Stefan Neculai"/><br/>
        <sub><b>Stefan Neculai</b></sub>
      </a><br/>
      <sub>Co-Founder</sub>
    </td>
  </tr>
</table>

---

## Find your way

- [dockazor.com](https://www.dockazor.com)
- [Docs](https://www.dockazor.com/docs/)
- [What is an agentic development environment?](https://www.dockazor.com/agentic-development-environment/)
- [Changelog](https://www.dockazor.com/changelog/)
- [FAQ](https://www.dockazor.com/faq/)
- [Write to us](https://www.dockazor.com/contact/)
