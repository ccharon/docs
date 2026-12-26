# disable attribution in Claude Code

By default Claude Code adds attribution to the git commits and pull requests it creates. The `attribution` block in `settings.json` turns this off.

Add this to `~/.claude/settings.json`:

```json
{
  "attribution": {
    "commit": "",
    "pr": "",
    "sessionUrl": false
  }
}
```

If the file already has content, add only the `attribution` block to the existing object.

| Name | Type | Default | Effect |
|---|---|---|---|
| `commit` | string | `Co-Authored-By: <model name> <noreply@anthropic.com>` | Text added to commit messages. An empty string hides it. |
| `pr` | string | `🤖 Generated with [Claude Code](https://claude.com/claude-code)` | Text added to pull request descriptions. An empty string hides it. |
| `sessionUrl` | boolean | `true` | Adds the claude.ai session link to commits and pull requests created from web or Remote Control sessions. `false` hides it. |

If `CLAUDE_CONFIG_DIR` is set, the file is `$CLAUDE_CONFIG_DIR/settings.json`. For a single project, use `.claude/settings.json` in the project directory.

Start a new session afterwards. Sessions that are already running may still use the old values.

## Known limitations

- Existing commits and pull requests keep their attribution.
- Cloud sessions do not read `~/.claude/settings.json`. Commit the block to `.claude/settings.json` in the repository instead.
- `attribution` needs Claude Code 2.0.62 or later, `sessionUrl` needs 2.1.183 or later.
- `"attribution": false` also works from 2.1.281 on. Older versions skip the whole settings file that contains it.
