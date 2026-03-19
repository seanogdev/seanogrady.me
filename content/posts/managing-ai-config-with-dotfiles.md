---
title: 'Save Your Progress: Managing AI Config with Dotfiles'
date: 2026-03-19
description: 'How I wrangled AI tool config into a single dotfiles repo using GNU Stow, symlinks and a healthy dose of stubbornness.'
tags: ['developer-tooling', 'ai', 'dotfiles']
coverImage: 'https://images.unsplash.com/photo-1760199789455-49098afd02f0?w=1200&q=80'
---

# Save Your Progress: Managing AI Config with Dotfiles

You spend months on your agent setup. You write the perfect CLAUDE.md, install skills that change how you work, tweak permissions and dial in hooks until everything behaves the way you think. That's a lot of effort to leave unversioned on a single machine. One dead MacBook and it's gone.

Every tool is needy about where its config lives, too. Cursor wants `.cursor/`, GitHub Copilot wants `.github/` and Claude wants `.claude/`. Windsurf, Codex, Gemini CLI and Roo Code all have their own config files, their own instruction formats and their own opinions about where things should go.

There's been some promising movement, though. The community has started to settle on `AGENTS.md`, an open standard that most of the major AI coding tools have adopted. Cursor, Copilot and Codex all read it. Even tools I'd never heard of read it. Except for one.

Anthropic's own CLI only reads `CLAUDE.md`. That's ironic, since Anthropic kick-started both skills and the CLAUDE/AGENTS file approach. They did at one point document how to get Claude to read `AGENTS.md`, but it was a paltry "add `@AGENTS.md` to your `CLAUDE.md`". They need to do better here.

So my workaround is a symlink. Or rather, a series of symlinks. It's symlinks all the way down.

## Finding a home for it all

Developers have version-controlled their shell config, editor settings and Git aliases for decades. Agent settings are more of the same: text files in your home directory that define how your tools behave. There are just more of them now, scattered across more directories than anyone asked for. Since it's Git, you get history too. If a tweak breaks something, roll it back.

I manage my [dotfiles](https://github.com/seanogdev/dotfiles) with [GNU Stow](https://www.gnu.org/software/stow/). You keep all your config files in one repo that mirrors your home directory, and Stow creates symlinks to put everything in the right place. My Fish shell config, Starship prompt, Ghostty settings and Git config all live in one repo and get linked into `$HOME` with a single command.

```sh
stow -d $HOME/projects/personal/dotfiles -t $HOME --no-folding --adopt --stow .
```

The `--no-folding` flag is important. Without it, Stow creates directory-level symlinks, so a tool writing a new file into `~/.claude/` would write it into your dotfiles repo. Pass `--no-folding` and Stow links each file on its own, so only the files you manage get linked.

Committing AI tool config to a public repo sounds risky, but Claude's `settings.json` doesn't hold much for me. It's permissions, hooks, environment flags and UI preferences. API keys live in environment variables, the keychain or the root `claude.json` file.

Adding AI config was straightforward. My `.agents/AGENTS.md` lives in the dotfiles repo, Stow links it to `~/.agents/AGENTS.md`, and a symlink from `.claude/CLAUDE.md` chains it through to Claude Code. The repo looks like this:

```sh
.agents/
├── AGENTS.md            # Global agent instructions (the source of truth)
├── .skill-lock.json     # Third-party skill versions
└── skills/              # Empty in repo, populated by the skills CLI

.claude/
├── CLAUDE.md            # Symlink to ../.agents/AGENTS.md
├── settings.json        # Claude Code settings, hooks, permissions
├── hooks/               # Pre-tool-use hooks (blocking rules)
└── commands/            # Custom slash commands
```

## A lock file beats committing skills

Skills are markdown files that give Claude Code specialised knowledge or workflows. There's a growing set of third-party ones for everything from Vue development to accessibility audits.

[Vercel's `skills` CLI](https://skills.sh/) is the best tool I've found for finding and managing them. Vercel aren't exactly the company I'd love to be championing, but credit where it's due. They've built the most practical way to browse, install and update skills from GitHub repos, and it handles versioning, lock files and installing for more than one agent.

My first approach was to copy the skill files straight into my dotfiles repo. Commit them, stow them, done. It worked, but it didn't scale. Every time a skill changed upstream, I had to pull the changes down by hand. Committing someone else's skill files also felt wrong from a licensing point of view. They aren't mine to redistribute.

A lock file is better. Vercel's CLI writes `.skill-lock.json`, which tracks the installed skills, their source repos and a content hash. The CLI installs the skill files into `~/.agents/skills/`, outside my dotfiles, so only the lock file gets committed. On a new machine, `skills experimental_install` restores everything from it.

```sh
# Install a skill globally, targeting Claude Code specifically
skills add anthropics/claude-plugins-official -g -a claude-code -s frontend-design -y

# Check for updates across all tracked skills
skills check

# Apply updates
skills update
```

The `-a claude-code` flag is key. It tells the CLI to copy the skill into `~/.claude/skills/`, where Claude Code looks for them, as well as the standard `~/.agents/skills/` directory other tools use.

## Private skills go through iCloud

Not everything goes in the public repo. I have a couple of private skills synced through iCloud and symlinked into `~/.claude/skills/`. They hold personal writing samples and preferences I don't want to publish, and iCloud keeps them portable without making them public.

## Three kinds of skills, three homes

That leaves three tiers of skills, each managed differently:

1. Third-party skills are managed by `npx skills` and tracked in the lock file, not committed to the repo. I install them with `skills add -g -a claude-code`.
2. My two custom skills are SKILL.md files committed to the dotfiles repo and stowed into `~/.claude/skills/`.
3. My two private skills sync through iCloud and get symlinked into place. They're never committed anywhere public.

Setting up a new machine takes three commands:

```sh
./setup.sh                      # Stow dotfiles, install Homebrew packages
skills experimental_install     # Restore third-party skills from lock file
./sync.sh                       # Pull fonts and private skills from iCloud
```

That restores my agent instructions, skills, hooks and permissions, along with my shell config, Git settings and terminal preferences. I'm ready to go in a few minutes.

## We need to do better

This isn't perfect. Needing symlinks to bridge `AGENTS.md` and `CLAUDE.md` is annoying. So is installing skills to both `~/.agents/skills/` and `~/.claude/skills/`. Stow's `--adopt` flag will happily pull files from your home directory into your repo when there's a conflict, which can catch you off guard.

But a year ago I was copying config between half a dozen directories with no shared format. `AGENTS.md` as a standard is a good thing, Vercel's skills CLI solves a real problem and Stow is still one of the most reliable Unix tools I use.

If Claude Code read `AGENTS.md` from `~/.agents/` for global config, I could drop some of this complexity.

I'm not holding my breath on that one...
