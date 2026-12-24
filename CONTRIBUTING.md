# Contributing to T3rmx UserBot

Thanks for contributing. Keep changes focused, reviewable, and safe for production deployments.

## Golden rules

1. **Touch only the files your change needs.** Do not mix unrelated changes, generated noise, or merge commits into a pull request.
2. **Do not edit files with the GitHub web or mobile file editor.** This repository uses root symlinks for its runtime layout:
   `ALJoker`, `JoKeRUB`, `l313l`, `bin`, `stringsetup.py`, `T3rmx-Plugins/assistant`, `T3rmx-Plugins/plugins`, `T3rmx_VC`, `t3rmx_vc`.
   The browser editor reads a symlink as a plain text file containing its target path and writes it back as a regular file (`120000` → `100644`), creates `*~HEAD` conflict files, and drops executable bits (for example on `T3rmx-Deploy/vps/install.sh`). That breaks imports and startup.
   Work from a local clone with Git instead.
3. **Keep executable bits and symlinks intact.** Before opening a PR, inspect `git diff --summary`; it should show only your intended file edits, with no mode changes or `*~HEAD` files.
4. **Never commit secrets.** No `.env`, `STRING_SESSION`, `APP_ID`, `API_HASH`, `TG_BOT_TOKEN`, `DATABASE_URL`, or private IDs.
5. **Keep T3rmx branding clean.** No legacy project names in code, menus, or filenames. See [BRANDING.md](BRANDING.md).
6. **Keep commands wired.** If you rename or add a `.command`, update every place it is advertised (Arabic menu sublists in `تفرعات الاوامر.py`, help text, manifests) and check for collisions with existing handlers.

## Case study: PR #2 ("Update The file of memes and the Arabic file")

PR #2 contained good content: 27 renamed Arabic meme commands in `T3rmx-UserBot/JoKeRUB/plugins/ميمز.py` with matching direct `t.me/T3rmx_memes/...` links in `T3rmx-UserBot/JoKeRUB/resources/arabic_memes.json`.

The PR was **closed without merging** because it was created through the GitHub mobile editor and also changed 17 unrelated files:

- converted 7 root symlinks (`ALJoker`, `JoKeRUB`, `T3rmx-Plugins/assistant`, `T3rmx-Plugins/plugins`, `bin`, `l313l`, `stringsetup.py`) into plain text files containing their target paths, and deleted the `T3rmx_VC` symlink;
- added 8 `*~HEAD` conflict junk files;
- removed the executable bit from `T3rmx-Deploy/vps/install.sh`;
- left the Arabic menu sublists pointing at the old command names, and `.بكاء` collided with the unanchored `.بك` handler.

The useful meme content was applied cleanly to `main` in commit `e4988d4`: only `ميمز.py`, `arabic_memes.json`, the `.بصمات ميمز*` / `.بصمات انمي` sublists in `تفرعات الاوامر.py`, and the anchored `بك$` handler in `الوهمي.py` were changed, with all symlinks preserved.

**Takeaway:** submit a clean, local-Git PR containing only the intended files, and verify command wiring before requesting review.

## Checks to run before opening a PR

```bash
python3 -m compileall -q T3rmx-UserBot
python3 scripts/check_command_wiring.py
python3 scripts/check_assistant_commands.py
python3 scripts/plugin_harness_v4.py
git diff --check
git diff --summary
```

`check_command_wiring.py` must report `0` unwired commands, `0` collisions, and `0` duplicate raw patterns. `git diff --summary` must show no unexpected symlink or mode changes.
