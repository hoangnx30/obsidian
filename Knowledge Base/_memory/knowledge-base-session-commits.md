---
name: knowledge-base-session-commits
description: Commit and push knowledge-base updates at the end of every session
type: user
modified: 2026-12-09
---

The knowledge base is versioned in Git. `~/.omp-kb/Knowledge Base/` resolves inside the Obsidian vault worktree at `/Users/hoangnguyen/Library/Mobile Documents/iCloud~md~obsidian/Documents/Hoang Obsidian`. **Why:** the user explicitly requires session knowledge to be saved in Git history and pushed to the remote, not only written to disk. **How to apply:** before ending any session that changes the knowledge base, stage the exact notes, memory indexes, wiki indexes and activity logs changed by that session, commit them with a concise descriptive message, push to the authorized `main` destination below, and verify that the remote branch contains the commit. A session with no knowledge changes needs no empty commit; publish any previously unpushed session knowledge when the intended destination is known.

The user authorizes routine knowledge-base commits and pushes without another confirmation. Do not stage unrelated vault contents or application repositories, reset other work, force-push, or rewrite shared history. Inspect the actual repository root, staging state and remote rather than assuming the Knowledge Base folder is a separate repository. If a push is rejected or authentication fails, preserve local commits and report the exact blocker. Use the authorized repository URL directly when a remote name is absent; ask for a destination only if none is recorded. Never claim an unverified push.

For knowledge-base commits, use `Hoang Nguyen <xuanhoang30071999@gmail.com>` for both author and committer. The user explicitly selected this email; it overrides fallback identities from application repositories. Supply it through Git author/committer environment variables for the commit command without changing Git configuration.

The authorized remote is `https://github.com/hoangnx30/obsidian`, branch `main`. It contains the complete vault, so knowledge files retain their `Knowledge Base/` prefix. Inspect Git tree paths with `git ls-tree --full-tree` when running from inside a subdirectory. The initial local bootstrap history is independent of remote main; publish scoped session changes from a checkout based on remote main rather than force-pushing that bootstrap history. Preserve unrelated remote edits. A publication checkout is available at `/tmp/obsidian-kb-main-publish`; if absent, recreate it from the authorized remote.

Related [[MEMORY]], [[M6 Shared Ref Doc Guard Scope]].
