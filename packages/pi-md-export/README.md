> ### Fork changes (`eeriemyxi-contributions/dot314`)
>
> Fork of [`w-winter/dot314`](https://github.com/w-winter/dot314) with the following changes to `pi-md-export`:
>
> - **Linux clipboard fix**: copying now uses `wl-copy` on Wayland and `xclip`/`xsel` on X11 instead of the native `@mariozechner/clipboard` module. That native module only writes to the X11 clipboard (missing the Wayland clipboard) and its X11 thread printed `Somebody else owns the clipboard now` straight to stdout, corrupting the Pi TUI. The native module is kept as a fallback on non-Linux.
> - **Save & open in editor**: new third `/md` menu option that writes a temporary Markdown export to `/tmp/pi-md-export/` and opens it in an editor. Editor resolution: `$VISUAL`/`$EDITOR` → GUI editors (`code -r`, `cursor -r`, `zed`/`zeditor`, `subl`) → terminal editors (`nvim`, `vim`, `nano`, `hx`/`helix`) launched in a new terminal window (`$TERMINAL`, Ghostty, kitty, Alacritty, foot, WezTerm, GNOME Terminal, Konsole, Xfce Terminal) or a new tmux window when inside tmux. Temp exports older than 24h are cleaned up on the next open; if no editor is found, the saved path is reported.

# Pi Markdown Export (`pi-md-export`)

Export your current Pi session to a readable Markdown transcript. The command can export either the current `/tree` branch or the full session file, and it can limit the output to the last N turns.

Outputs can be copied to clipboard or saved under `~/.pi/agent/pi-sessions-extracted/`.

## Install

From npm:

```bash
pi install npm:pi-md-export
```

From the dot314 git bundle (filtered install):

Add to `~/.pi/agent/settings.json` (or replace an existing unfiltered `git:github.com/w-winter/dot314` entry):

```json
{
  "packages": [
    {
      "source": "git:github.com/w-winter/dot314",
      "extensions": ["extensions/md.ts"],
      "skills": [],
      "themes": [],
      "prompts": []
    }
  ]
}
```

## Usage

- Command: `/md`

Tool calls and thinking blocks are excluded by default for a clean conversation-focused export.

Options:
- `/md` — export the current `/tree` branch
- `/md all` or `/md file` — export the full session file instead of the current branch
- `/md <N>` — export only the last **N turns** (a turn is `[user message → assistant message]`), e.g. `/md 2`
- `/md t` — include thinking blocks (also accepts `think`, `thinking`)
- `/md tc` — include tool calls (invocations + results)
- `/md tc -<toolname>` — exclude exact tool name(s), e.g. `/md tc -bash -read`
- `/md tc +<toolname>` — exclude all tool names except the whitelisted exact tool name(s), e.g. `/md tc +ask`

Tool filtering:
- tool-name matching is exact and case-insensitive
- tool filters require `tc`; `/md +ask` is invalid, but `/md tc +ask` is valid
- `+all` and `-all` are not supported; use `/md tc` for all tools or `/md tc +tool` for whitelisting
- a tool filter applies to both the assistant-side tool call line and the matching tool-result block

Flags combine freely: `/md tc t all 3` exports the last 3 turns of the full session file with tool calls and thinking.

## Notes

- If you are running an ephemeral session (no session file), export is not available
