---
name: build-datetime-version
description: Mandatory whenever an AI assistant creates or edits code for an app that shows "Build YYYY-MM-DD HH:MM:SS" (with an optional version) in a footer, about box or status area. Every response that changes code must set the build stamp of every changed file as its final edit, from a real clock reading taken at that moment, or as "unknown" plus an incrementing version when no clock is available, verify it, and state it in the reply. Also covers the "New" tag that appears next to the build stamp the first time the browser loads a build it has not loaded before (including when it has no earlier build on record), and how every element this skill adds must take its colours, type and shape from the host app's own styling. Covers reading the clock, the exact format, where the stamp lives (one per delivered file), the New tag, patch-delivery rules, failure modes, automation, the link to the changelog date, and a checklist.
---

# Build datetime / version

The app shows when its code was last changed, so the user can trust that they are running the latest version. When the AI has a real clock, the timestamp is the only marker. When the AI has no clock, the timestamp is `unknown` and a version number is added so the change is still traceable. The first time the page loads a build this browser has not loaded before (or this browser has no earlier build on record), a small **New** tag appears just before the stamp. The build is saved at that moment, so the tag does not appear again on refresh until the next new build (section 3a).

## 1. The rule

> **Any response that creates or modifies code must end its editing with an updated build stamp (and version, if there is no clock) in every file it changed, and must say what they are.**

- "Modifies code" means any change to a delivered file: logic, markup, styles, configuration, comments or whitespace. If the bytes change, that file's stamp changes.
- It does not apply to responses that change nothing (explanations, reviews, questions), or to files that are not code (for example a Markdown skill or notes file).
- The stamp edit is the **last** edit of the response, after all other changes, after tests and after any fix a test led to. If a response makes several edits, set the stamp once per file, at the end.
- A follow-up prompt that edits the code again gets a **new** stamp. Never reuse the previous value.
- With a real clock, the new stamp must be later than the previous real stamp.
- **Several files in one response:** every file whose bytes changed gets the **same** new stamp, from one clock reading. A file that did not change keeps its old stamp. Do not stamp a file you did not touch, and do not leave a touched file behind.

## 2. Two cases

### Case A: a real clock is available

- Use the current time in the user's timezone (section 4 says how to get it).
- Format: `YYYY-MM-DD HH:MM:SS` (24-hour, zero-padded, a single space, no timezone suffix).
- **No version number is shown.** When the timestamp is trustworthy, a version adds nothing. Set `BUILD_VERSION = null`.

### Case B: no clock is available

The AI has no tool that returns the time, no timestamp in the conversation or system context, and the user has not told it the time (ask first, see section 4).

- Set `BUILD_STAMP = 'unknown'`.
- Set `BUILD_VERSION` to an integer: `1` if the previous build had a real stamp, otherwise the previous version plus 1. It increases on every code change made without a clock.
- The footer shows the reason: `Build unknown · v3 (AI had no clock access — version bumped.)`.
- As soon as a real clock is available again, return to Case A: write the real stamp and set `BUILD_VERSION = null`.

## 3. One source of truth per file

Each delivered code file that carries a stamp holds exactly **one** pair of values, as plain constants that the AI edits. The footer (or About box) only displays them.

```html
<script>
/* BUILD STAMP: on EVERY code change set BUILD_STAMP to the current local time (YYYY-MM-DD HH:MM:SS).
   If no clock is available set BUILD_STAMP = 'unknown' and increment BUILD_VERSION; with a clock set BUILD_VERSION = null. */
const BUILD_STAMP   = '2026-01-01 09:30:00'; // BUILD_STAMP
const BUILD_VERSION = null;                  // BUILD_VERSION
const BUILD_NOTE    = 'AI had no clock access — version bumped.';
</script>
<span id="build" class="status-build" title="Build date and time (local)"></span>
<script>
/* Display only. showBuild() is defined in section 3a (it also adds the New tag). */
showBuild(document.getElementById('build'), 'index.html');
</script>
```

The minimal display, if the project does not want the New tag, is:

```js
el.textContent = BUILD_STAMP !== 'unknown'
  ? 'Build ' + BUILD_STAMP
  : 'Build unknown · v' + BUILD_VERSION + ' (' + BUILD_NOTE + ')';
```

Rules:

- **Style these elements from the host app** (section 3b). The snippets show structure only.
- **Never compute the stamp in the browser.** Code like `new Date()` at page load, or a value read back from localStorage, shows when the page was *opened*, not when the code was *built*. The browser clock always works, so such code also makes the "no clock" case impossible to represent. The AI edits the constants; the page only displays them. The New tag (section 3a) is the one thing the page may remember, and it never changes the stamp: it only compares the constants with the last build this browser loaded.
- Use the names `BUILD_STAMP` and `BUILD_VERSION`, with the `// BUILD_STAMP` and `// BUILD_VERSION` markers on their lines so both can be found by searching. If an existing file uses other names (for example `const BUILD` or a hardcoded `BUILD: …` in the markup), convert it to this pattern in the same change, unless the user says to keep theirs.
- Keep the maintenance comment directly above the constants.
- Do not duplicate the values in comments, titles or meta tags. A footer that is plain text in the markup must be filled from the constants, not typed separately.

### Projects with more than one file

- Prefer one stamp **per file that can be delivered or cached separately** (for example the main page and a plugin script it loads). Each has its own `BUILD_STAMP` / `BUILD_VERSION` pair and its own markers. This is what shows the user that a stale cached copy of one file is still being served while the other is current.
- The page's footer shows its own stamp. Secondary files report theirs to the page (for example through a small `addBuild(name, stamp)` hook), and the page lists them all, for instance in a hover or About box.
- Files that are always bundled and delivered together may share one stamp in a single file instead. State which approach the project uses in its standing instructions.
- Within one response the stamps of all changed files are identical (section 1).

## 3a. The New tag

The first time the page loads a build that this browser has not loaded before, a small **New** tag is shown directly before the build stamp, and that build is saved straight away. On every refresh after that, the saved build matches and no tag is shown, until a new build is delivered. This includes the case where the browser has **no saved build at all** (a first visit, cleared site data, a renamed file key): with nothing to compare against, the build counts as new. The tag is the quickest confirmation that an update (or a cache refresh) has arrived.

### Behaviour

- **Build id** = `BUILD_STAMP` + `'|'` + `BUILD_VERSION` (empty when `null`). Compare ids as strings for equality only. Do not try to order them: any difference means a new build. Including the version means a clockless build (`unknown · v3` to `unknown · v4`) still triggers the tag.
- **Seen id** = the last build id this browser loaded, stored in `localStorage` under `build-seen:<file key>`. There is one key per stamped file, so a secondary file reports its own New state.
- **Seen id differs from the current id, or there is no seen id** (first visit, cleared storage, new file key): show the tag **and save the current id immediately**, in the same page load. No click is needed.
- **Seen id equals the current id** (any refresh of a build already loaded): no tag.
- **The tag is shown for that one page view only.** It is gone on the next refresh. Clicking it removes it early, but the click is optional and stores nothing.
- **Storage unavailable or blocked**: reading the seen id fails, which counts as "no seen id", so the tag shows; saving fails silently, so the tag shows again on each load. Do not throw. The stamp itself still displays, because it does not depend on storage.
- The AI never sets the seen id. It is per-browser state; the AI only edits `BUILD_STAMP` and `BUILD_VERSION`.

### Reference implementation

```html
<style>
  /* Point the first three lines at the app's OWN tokens (section 3b): rename --accent, --on-accent and
     --radius-chip to whatever the app calls them. Never paste literal colours or radii here. */
  .build-new {
    --new-bg: var(--accent, currentColor);
    --new-fg: var(--on-accent, Canvas);
    margin-right: .5em; padding: .05em .55em; border: 0;
    border-radius: var(--radius-chip, 999px);
    font: inherit; font-size: .8em; font-weight: 600; line-height: 1.5; cursor: pointer;
    background: var(--new-bg); color: var(--new-fg);
  }
  .build-new:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }
  @media (prefers-reduced-motion: no-preference) {
    .build-new { animation: build-new-pulse 2.4s ease-out 2; }
    @keyframes build-new-pulse {
      from { box-shadow: 0 0 0 0 color-mix(in srgb, var(--new-bg) 50%, transparent); }
      to   { box-shadow: 0 0 0 .6em color-mix(in srgb, var(--new-bg) 0%, transparent); }
    }
  }
</style>
<script>
/* Fills `el` with the stamp (from the constants only). If this browser has not loaded this exact build before
   (or has no stored build), shows a "New" tag and saves the build at once, so a refresh shows no tag. */
function showBuild(el, key) {
  el.textContent = BUILD_STAMP !== 'unknown'
    ? 'Build ' + BUILD_STAMP
    : 'Build unknown · v' + BUILD_VERSION + ' (' + BUILD_NOTE + ')';

  const old = el.previousElementSibling;
  if (old && old.classList.contains('build-new')) old.remove();   // safe to call twice

  const id = BUILD_STAMP + '|' + (BUILD_VERSION === null ? '' : BUILD_VERSION);
  const k  = 'build-seen:' + key;
  let seen = null;                                                 // null = nothing to compare to
  try { seen = localStorage.getItem(k); } catch (e) {}             // blocked storage also reads as null
  if (seen === id) return;                                         // already loaded this build: no tag

  try { localStorage.setItem(k, id); } catch (e) {}                // save now, so a refresh shows no tag

  const tag = document.createElement('button');
  tag.type = 'button';
  tag.className = 'build-new';
  tag.textContent = 'New';
  tag.title = 'This build is new to this browser. Click to hide.';
  tag.setAttribute('aria-label', 'New build, hide');
  tag.addEventListener('click', () => tag.remove());               // optional early dismiss; stores nothing
  el.insertAdjacentElement('beforebegin', tag);
}
</script>
```

Notes:

- Use a real `<button>` so the tag is keyboard-reachable. Keep the text as sentence-case "New".
- Colours, type and shape come from the host app, not from this skill: follow section 3b before writing any CSS. The pulse runs twice, takes its colour from the tag's own fill, and is disabled under `prefers-reduced-motion`.
- **Several files**: call `showBuild` (or an equivalent that takes the file's own constants) once per stamped file, each with its own key. In the page footer show one tag if any file is new, and list the per-file stamps in the hover or About box, each with its own tag.
- Keep the file key stable (the file name). Renaming the key makes every returning user look like they have no saved build, so they all see the tag once.
- Do not read or write the seen id from anywhere except `showBuild`.

## 3b. Match the app's style

Everything this skill adds to an app (the build text, the New tag, the per-file list in an About box or tooltip) must look like it was always part of that app. The snippets in this skill are structure and behaviour only. Their colours, fonts and radii are neutral placeholders that the AI **replaces with the app's own**. Never ship the snippet's look to an app that has its own.

### Procedure (before writing any CSS for these elements)

1. **Read the app's styling first.** Find, in the app's CSS and markup: its colour tokens (accent or primary, the text colour that sits on the accent, background, surface, text, muted text, border), font family and sizes, border radius, spacing scale, focus style, and how dark mode is switched (a `prefers-color-scheme` block, a class, or a data attribute). Also note any existing badge, chip, pill or tag component, and how the footer or status area is styled.
2. **Reuse before creating.** If the app already has a badge, chip or pill style, put that class on the tag (`class="build-new chip"`) and add only what is missing (the dismiss behaviour, spacing). Do not build a second look for the same idea.
3. **Map to tokens, never to values.** Point `--new-bg`, `--new-fg` and the radius at the app's variables (for example `var(--primary)`, `var(--on-primary)`, `var(--radius-sm)`). If the app has no tokens, copy the value from the app's own comparable rule (its primary button or existing badge) so the two stay in sync, and say so in the reply. Do not use colours from the snippet, from this skill's examples, or invented ones.
4. **Let the theme follow the tokens.** Because tokens already change with light, dark or custom themes, write no separate dark-mode rules for these elements and do not add a `prefers-color-scheme` block the app does not use. Whatever mechanism the app uses to switch theme must restyle the tag with no extra work.
5. **Inherit type, size and colour.** The build text uses `font: inherit` and `color: inherit` inside the footer or status area (no colours or font names of its own). The tag is sized in `em` relative to that text. Keep the app's label conventions: sentence case unless the app uses upper case for labels, and the app's UI language for the word "New".
6. **Keep it legible.** The tag text must have at least 4.5:1 contrast with its fill in **every** theme the app offers. If the accent and its on-colour fail that, or the app has no on-accent token, use the app's quiet neutral chip styling (surface, text and border tokens) instead. A subtler tag is better than an illegible one.
7. **Do not disturb the layout.** The stamp and tag must not change the height or spacing of the footer or status area, and must stay on the baseline of the stamp. Reuse the app's focus-ring style for the tag button if it has one.
8. **Placement follows the app.** Put the stamp where the app already shows status or "about" information. If the app has no such place, use the least intrusive existing one (an About or Settings screen) rather than adding a new bar.
9. **Verify.** Check the stamp and tag in each theme the app has (at least light and dark): readable, correctly coloured from the tokens, nothing overflowing on a narrow screen. Name the tokens used in the reply.

The same rules apply when the app's theme changes later: the tag should follow without anyone touching it.

## 4. Getting the real time

The AI must read a real clock. It must not guess, reuse the previous stamp, or use dates remembered from training. In order:

1. **A tool**: run a shell command in the user's timezone, for example `TZ=<IANA zone> date '+%Y-%m-%d %H:%M:%S'`, or call a time tool provided by the environment.
2. **A timestamp in the conversation or system context**, converted to the user's local zone.
3. **Ask the user** for the current time, if the conversation allows it and the change is not urgent.
4. **Otherwise use Case B.** Do not invent a time and do not add a minute to the old stamp.

The user's timezone: if it is not recorded in the project's instructions, ask once and record it there (for example `Timezone: Australia/Hobart`). Use local time including daylight saving. If the sandbox clock is UTC, convert it; never present UTC as local time.

Sanity check: if the clock returns a year before the current one (or a date earlier than the previous real stamp), treat the clock as suspicious and use Case B.

**One reading, taken last.** Read the clock once, as the final step before writing the stamps, and reuse that reading for every file stamp and for the changelog date (section 10). Do not read it at the start of a long task and carry the value forward.

## 5. Procedure for every code-changing response

1. Make all the requested code changes, and run any tests or checks, including fixes they lead to.
2. List the files whose bytes changed.
3. Read the clock (section 4). Choose Case A or Case B.
4. Set `BUILD_STAMP` and `BUILD_VERSION` in each changed file accordingly. This is the last edit.
5. **Verify**: search each changed file for the two markers. There must be exactly one `BUILD_STAMP` assignment and one `BUILD_VERSION` assignment per file; the stamp is `unknown` or matches the format and is later than the previous real stamp; the version is `null` with a real stamp and an integer when the stamp is `unknown`; all files changed in this response show the same stamp.
6. **Report** in one line at the end of the reply:
   - Case A: `Build stamp set to 2026-11-04 14:32:07 (index.html, gist_sync.js).`
   - Case B: `No clock available: build stamp unknown, version set to v3 (index.html).`

If the response added or restyled the build stamp or New tag, add the tokens used (for example `New tag styled with --primary / --on-primary`). The reported line is evidence. A user who does not see it knows the rule was skipped.

## 6. When the response delivers patches instead of the whole file

Patch lists are where the stamp is most often forgotten.

- **The stamp edit is always item 0**, written out in full with the old and new lines, once for each file being patched:

  ```
  0. Build stamp (index.html)
  Find:    const BUILD_STAMP   = '2026-11-03 11:07:02'; // BUILD_STAMP
           const BUILD_VERSION = null;                  // BUILD_VERSION
  Replace: const BUILD_STAMP   = '2026-11-04 14:32:07'; // BUILD_STAMP
           const BUILD_VERSION = null;                  // BUILD_VERSION
  ```
- If the old values are unknown (the AI has only part of the file), tell the user to replace the two whole lines marked `BUILD_STAMP` and `BUILD_VERSION`.
- A single-snippet answer still includes the two lines and says where they go.

## 7. Failure modes to avoid

| Mistake | Why it happens | Fix |
|---|---|---|
| Stamp not touched | The change felt small | Any byte change counts |
| Placeholder or round time like `12:00:00` | No clock, or guessing | Read the clock; with none, use Case B |
| Copying the previous stamp | Laziness | Verify the stamp is new |
| Stamp computed with `new Date()` in the page | Looks automatic | It shows page-load time. Use edited constants |
| Clock read at the start of a long task | Convenient | Read it once, last (section 4) |
| Stamp set, then more edits or test fixes | Bad ordering | Stamp is the last edit |
| Version left in place after a real clock returns | Forgot to reset | Case A sets `BUILD_VERSION = null` |
| Version not incremented in Case B | Thinking "unknown" is enough | Each clockless change bumps it |
| One changed file stamped, another forgotten | Several files in one reply | List changed files; stamp all of them identically |
| Unchanged file re-stamped | Over-eager | Only changed files |
| Two stamps in the same file that differ | Duplicate locations | One pair of constants per file |
| Footer text typed by hand in the markup | Looks simpler | Fill it from the constants |
| UTC shown as local | Sandbox clock is UTC | Convert to the user's zone |
| Stamp in a different message from the code | Split work | Same response as the code change |
| Patches posted without the stamp | Patch delivery | Item 0 rule |
| New tag never appears | Seen id is saved before it is compared, or overwritten on every load | Compare first, then save the current id only when it differed (section 3a) |
| New tag not shown when there is no seen id | Missing id treated as "nothing to flag", or the id written silently before the tag is decided | No seen id means show the tag, then save the id |
| New tag appears again on every refresh | Seen id not saved when the tag is shown, or saved only on click | Save the current id at the moment the tag is shown; no click needed |
| New tag hidden when storage is blocked | Storage error handled by returning early | A failed read counts as "no seen id": show the tag; a failed save is ignored |
| New tag not triggered on a clockless build | Only `BUILD_STAMP` compared | Compare stamp and version together |
| AI writes the seen id or hardcodes the tag | Misreading the feature | The tag is per-browser state; the AI only edits the constants |
| Tag keeps the skill's green (or any colour) that is not the app's | Snippet pasted as is | Map to the app's tokens (section 3b) |
| Tag unreadable in dark or custom themes | Literal colours, or no contrast check | Tokens only; 4.5:1 in every theme; else neutral chip tokens |
| A second, different badge style added | App's existing chip not reused | Reuse the app's badge class |
| Own `prefers-color-scheme` block added to an app that switches theme by class | Copying the snippet's habits | Follow the app's theme mechanism through its tokens |
| No build line at the end of the reply | Forgot | Section 5 step 6 |

## 8. Make it hard to forget

1. **Say it in three places the assistant always sees:** this skill, the maintenance comment above the constants, and the project's standing instructions. Suggested standing instruction:

   > Whenever you create or modify any code file in this project, as your final edit set `BUILD_STAMP` to the current local time (`YYYY-MM-DD HH:MM:SS`, timezone `<zone>`) from a real clock and set `BUILD_VERSION = null`, in every file you changed, using one clock reading. If you cannot read a clock, ask me for the time; if that is not possible set `BUILD_STAMP = 'unknown'` and increase `BUILD_VERSION` by 1. Verify there is exactly one assignment of each per file, and end your reply with the build stamp line.

2. **Automate if there is a build step.** Prefer injecting the time at build time over editing by hand:

   ```sh
   # stamp.sh : run before saving or committing
   TZ=Australia/Hobart date '+%Y-%m-%d %H:%M:%S' | xargs -I{} \
     sed -i.bak "s/^const BUILD_STAMP *= '.*'; \/\/ BUILD_STAMP/const BUILD_STAMP   = '{}'; \/\/ BUILD_STAMP/; s/^const BUILD_VERSION *= .*; \/\/ BUILD_VERSION/const BUILD_VERSION = null;                  \/\/ BUILD_VERSION/" app.html && rm app.html.bak
   ```

   Wire it into a pre-commit hook, an npm `prebuild` script or a file watcher. With a bundler, inject the value at build time (a define plugin) and never edit it by hand.

3. **Check script.** A small script (pre-commit or CI) that fails when a file's modification time is more than a minute newer than its `BUILD_STAMP`, when more than one assignment of either constant exists in a file, or when `BUILD_VERSION` is set while the stamp is a real time.

4. **Single-file fallback.** Optionally show `document.lastModified` in the tooltip. It is not a replacement, but a mismatch with the stamp reveals a forgotten update.

5. **Visible freshness.** Show the stamp, and its New tag, in the footer on every screen size, or at least in an About box.

## 9. Acceptance checklist

- [ ] Each stamped file has exactly one `BUILD_STAMP` and one `BUILD_VERSION` assignment, with markers and the maintenance comment.
- [ ] The footer text is generated from the constants only; no clock code runs in the page.
- [ ] With a clock: format `YYYY-MM-DD HH:MM:SS`, user's timezone, read last, later than before, `BUILD_VERSION = null`, footer reads `Build <stamp>`.
- [ ] Without a clock: stamp `unknown`, version incremented, footer shows the version and reason.
- [ ] Every file changed in the response has the same new stamp; unchanged files kept theirs.
- [ ] After a second code-changing prompt in the same chat, the stamp (or version) has changed again.
- [ ] Patch deliveries list the stamp edit as item 0 for each patched file.
- [ ] Style: the build text, New tag and any per-file list use the app's own tokens, fonts, radius and existing badge class (section 3b); no literal colours from the skill; legible (4.5:1) in every theme; footer layout unchanged; the reply names the tokens used.
- [ ] New tag: on the first load of a build (no seen id, or an older one) the tag appears and the current id is saved at once; a refresh shows no tag; no click is needed; changing `BUILD_STAMP` (or `BUILD_VERSION` when the stamp is `unknown`) brings the tag back on the next load, once; with storage blocked the tag shows, the stamp still shows and nothing throws.
- [ ] Every code-changing reply ends with the build line from section 5.
- [ ] If the project has a changelog, its entry date matches the date of the stamp (section 10).

## 10. Working with the changelog

If the project uses the changelog-keeper skill:

- A changelog entry's `date` is the date part of the same real clock reading used for the stamp (in the user's timezone). Never take the date from memory, from the previous entry, or from a guess.
- When there is no clock (Case B), ask the user for the date. If they cannot say, leave the date for them to fill in and say so. Do not invent one.
- The version in the changelog (`APP_VERSION`) and the build stamp are separate things: the changelog version marks a release, the build stamp marks the last edit. Updating one does not replace updating the other.
- A reply that changes code ends with both lines: the changelog line (version and entries) and the build line.