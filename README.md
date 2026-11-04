# my-claudemd

My global `CLAUDE.md` for [Claude Code](https://claude.com/claude-code): the instructions it follows in every project, covering git workflow, what goes into commits, keeping READMEs current, and how to hand over documents.

Claude Code reads the global file from `~/.claude/CLAUDE.md`. That path is a symlink to this repo, so the file is versioned.

## Use it

```sh
git clone https://github.com/EthanMcDonnell/my-claudemd.git ~/Development/my-claudemd
mv ~/.claude/CLAUDE.md ~/.claude/CLAUDE.md.bak 2>/dev/null   # keep any existing one
ln -s ~/Development/my-claudemd/CLAUDE.md ~/.claude/CLAUDE.md
```

Edit `CLAUDE.md` here, or through the symlink, and commit as usual. Keep it free of anything personal, since this repo is public.
