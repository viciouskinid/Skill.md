---
name: html-app-icon-bundle
description: Ship any single-file HTML app Andrew builds (hosted on GitHub Pages or linked from his link page) together with real icon PNG files and a fresh build stamp, instead of delivering the HTML alone. Use this skill whenever Andrew finishes, edits, fixes, versions, delivers, uploads, publishes or pushes an HTML app or page to GitHub, and whenever an icon, favicon, logo, apple-touch-icon or link-page tile icon is mentioned or missing, even if he never says "png". Inline data: URI favicons cannot be fetched by favicon services, so the icon must be a real file at the repo next to the HTML. Extracts or generates icon-64.png and icon-192.png, rewrites the head links, bumps BUILD_STAMP, syntax-checks the inline scripts, and delivers all files together for ONE commit.
---

# HTML app + icon bundle

## Why this exists

Favicon fetchers (Google `s2/favicons`, DuckDuckGo, `/favicon.ico` lookups) and link previews cannot read an inline `data:image/png;base64,...` icon. Andrew's link page showed a generic globe for an app whose icon was inline. Fix: every delivery is a **set of files**: the HTML plus real PNG icons beside it, with relative links in the `<head>`.

| File (beside the HTML) | Size | Used by |
|---|---|---|
| the app HTML (usually `index.html`) | n/a | the app |
| `icon-64.png` | 64x64 | `<link rel="icon">` |
| `icon-192.png` | 192x192 | `<link rel="apple-touch-icon">`, link page tile, `og:image` |

## Known apps (add a row when Andrew mentions a new one)

| App | Repo | Pages URL | Entry file |
|---|---|---|---|
| Bulk Push for GitHub | `viciouskinid/Github-Bulk-Uploader` | `https://viciouskinid.github.io/Github-Bulk-Uploader/` | `index.html` |
| Link page | `andrewcrippstn/link_page` | n/a (also has its own tile icons) | `index.html` |

Raw HTML for a known repo: `https://raw.githubusercontent.com/<repo>/main/<entry>` (reachable with `curl` from the container).

## Rules

- **Targeted edits only.** Do not rebuild or restructure an app. If something is broken, debug the root cause. Change only what Andrew asked, the icon links and the build stamp.
- Bump the build stamp on EVERY change (many of Andrew's apps say so in a header comment). The script below does it in Hobart time.
- Never deliver the HTML without its icon files, and never leave a `data:` URI inside `<link rel="icon">` / `apple-touch-icon`.
- Never delete an inline `data:image/` you do not recognise; report it.

## Workflow

1. **Identify the app.** Entry file, repo, Pages URL (see table). If the Pages URL is unknown, do not block: run without `--pages-url` (no `og:image` is added) and say so.
2. **Get the HTML.** Prefer a copy Andrew uploaded this session (`/mnt/user-data/uploads`); it may be newer than `main`. Otherwise `curl` the raw URL into a working folder.
3. **Apply the requested change** (if any), surgically.
4. **Run the prepare script** (below) from the folder holding the HTML:
   ```bash
   rm -f /tmp/chk_*; python3 prepare_icons.py ENTRY.html --pages-url https://user.github.io/Repo/ [--src new_icon.png]
   for f in /tmp/chk_*; do node --check "$f" || echo "SYNTAX ERROR $f"; done
   ```
   - No `--src`: it extracts the largest inline icon already in the HTML.
   - `--src`: Andrew supplied a new image; it is squared and resized (transparency kept).
   - Icon links already point at real files that exist: head is left alone.
   - No icon anywhere: a placeholder (rounded square, first letter of the title) is generated. Tell Andrew it is a placeholder.
   - SVG or emoji favicon: the script stops. Convert it to PNG (`rsvg-convert -w 512 in.svg -o in.png`, or cairosvg if installed) and pass it with `--src`.
5. **Read its output.** Check the remaining `data:image/` count. A header logo `<img>` or a manifest may still hold one; leave unknown ones, mention them.
6. **Deliver everything together.** Copy the HTML, `icon-64.png`, `icon-192.png` (and any other changed files) to `/mnt/user-data/outputs/`, then `present_files` with the HTML first.
7. **Tell Andrew, briefly:**
   - Upload all of them to the same folder in the repo, in **one commit** (the uploader works for this).
   - A bare Pages URL only serves `index.html`; if the entry has another name, the URL needs the filename (or rename it to `index.html`). For an app in a repo subfolder, the icons go beside it.
   - After Pages redeploys, open `<pages-url>/icon-192.png` to confirm it loads as an image.
   - What changed in the HTML (icon links, build stamp, plus anything requested).

## Link page tile

Simplest and most reliable: set the tile's icon field to the direct URL `<pages-url>/icon-192.png`. No code change.

Only if Andrew wants `TRUE` to auto-detect the page's own icon for every `github.io/<repo>/` tile, make two edits in the link page `index.html` (also bump its `BUILD:` footer, `APP_VERSION` and add a `CHANGELOG` entry):

1. In `render()`, replace the `iconLower === 'true'` favicon URL with:
   ```js
   iconUrl = /^https?:/i.test(item.url)
       ? `https://www.google.com/s2/favicons?sz=128&domain_url=${encodeURIComponent(item.url)}`
       : `https://www.google.com/s2/favicons?sz=128&domain=${item.url.replace('#','')||'example.com'}`;
   ```
2. In `IconCache`'s `candidates()`:
   ```js
   let d = new URLSearchParams(m[1]).get('domain_url') || new URLSearchParams(m[1]).get('domain') || '';
   ```

Google caches favicons, so an old icon can linger; the direct icon URL bypasses that.

## prepare_icons.py

Save as `prepare_icons.py` (needs Pillow; `date` for the stamp; `node` optional for the syntax check). Tested on inline-icon, already-fixed, SVG and no-icon cases; it is safe to re-run.

```python
#!/usr/bin/env python3
"""usage: python3 prepare.py ENTRY.html [--pages-url https://user.github.io/Repo/] [--src new_icon.png]"""
import re, io, sys, base64, pathlib, subprocess, argparse
from PIL import Image, ImageDraw, ImageFont
ap = argparse.ArgumentParser()
ap.add_argument('entry'); ap.add_argument('--pages-url', default=''); ap.add_argument('--src', default='')
a = ap.parse_args()
p = pathlib.Path(a.entry); out = p.parent; h = p.read_text(encoding='utf-8'); notes = []
ICON_REL = re.compile(r'''rel=["'](?:shortcut )?(?:icon|apple-touch-icon(?:-precomposed)?)["']''', re.I)
LINK = re.compile(r'[ \t]*<link\b[^>]*>[ \t]*\n?', re.I)
href = lambda t: (re.search(r'''href=["']([^"']*)''', t) or [None, ''])[1]
tags = [m for m in LINK.finditer(h) if ICON_REL.search(m.group(0))]

def square(im):
    im = im.convert('RGBA'); w, k = im.size; s = max(w, k)
    c = Image.new('RGBA', (s, s), (0, 0, 0, 0)); c.paste(im, ((s - w) // 2, (s - k) // 2)); return c

src = Image.open(a.src) if a.src else None
if src is None:                                   # largest inline icon already in the HTML
    for m in tags:
        d = re.search(r'''href=["']data:image/(?:png|jpeg|webp|x-icon|vnd\.microsoft\.icon);base64,([A-Za-z0-9+/=]+)''', m.group(0), re.I)
        if d:
            im = Image.open(io.BytesIO(base64.b64decode(d.group(1))))
            if src is None or im.size[0] > src.size[0]: src = im
files = [href(m.group(0)) for m in tags if not href(m.group(0)).startswith('data:')]
if src is None and files and all((out / f).exists() for f in files):
    notes.append('icon links already point at real files: ' + ', '.join(files) + ' (head left unchanged)')
else:
    if src is None and any(href(m.group(0)).startswith('data:') for m in tags):
        sys.exit('FAIL: the icon is an inline data URI this script cannot decode (SVG/emoji?). Convert it to a PNG and re-run with --src.')
    if src is None:                               # no icon at all: simple placeholder tile
        t = re.search(r'<title>\s*(.*?)\s*</title>', h, re.S | re.I)
        src = Image.new('RGBA', (512, 512), (0, 0, 0, 0)); d = ImageDraw.Draw(src)
        d.rounded_rectangle((0, 0, 511, 511), 110, fill='#536dfe')
        try: f = ImageFont.truetype('/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf', 300)
        except Exception: f = ImageFont.load_default()
        d.text((256, 256), (t.group(1)[:1] if t else 'A').upper(), font=f, fill='white', anchor='mm')
        notes.append('PLACEHOLDER icon generated (no icon existed). Tell Andrew; he can supply a real one.')
    s = square(src)
    if s.size[0] < 192: notes.append(f'source icon is only {s.size[0]}px; icon-192.png is upscaled and will look soft')
    s.resize((192, 192), Image.LANCZOS).save(out / 'icon-192.png', optimize=True)
    s.resize((64, 64), Image.LANCZOS).save(out / 'icon-64.png', optimize=True)
    for m in reversed(tags): h = h[:m.start()] + h[m.end():]
    block = '<link rel="icon" type="image/png" sizes="64x64" href="icon-64.png">\n<link rel="apple-touch-icon" sizes="192x192" href="icon-192.png">\n'
    if a.pages_url and not re.search(r'''property=["']og:image["']''', h, re.I):
        block += f'<meta property="og:image" content="{a.pages_url.rstrip("/")}/icon-192.png">\n'
    t = re.search(r'</title>[ \t]*\n?', h, re.I) or re.search(r'<head[^>]*>[ \t]*\n?', h, re.I)
    if not t: sys.exit('FAIL: no <head> found')
    h = h[:t.end()] + block + h[t.end():]
    notes.append('wrote icon-64.png + icon-192.png and rewrote the icon links')

stamp = subprocess.check_output(['date', '+%Y-%m-%d %H:%M:%S'], env={'TZ': 'Australia/Hobart'}).decode().strip()
h, n = re.subn(r'''((?:const|let|var)\s+BUILD_STAMP\s*=\s*['"])[^'"]*(['"])''', lambda m: m.group(1) + stamp + m.group(2), h, count=1)
if not n: h, n = re.subn(r'(BUILD:\s*)\d{4}-\d\d-\d\d \d\d:\d\d:\d\d', lambda m: m.group(1) + stamp, h, count=1)
notes.append(f'build stamp -> {stamp}' if n else 'no build stamp convention found; left alone')
p.write_text(h, encoding='utf-8')

bad = [m.group(0).strip()[:70] for m in LINK.finditer(h) if ICON_REL.search(m.group(0)) and re.search(r'href=["\']data:', m.group(0))]
assert not bad, f'icon link still a data URI: {bad}'
assert h.lower().count('<script') == h.lower().count('</script>'), 'unbalanced <script> tags'
k = 0
for attrs, body in re.findall(r'<script([^>]*)>(.*?)</script>', h, re.S | re.I):
    mod = re.search(r'type=["\']module', attrs, re.I)
    if 'src=' in attrs.lower() or ('type=' in attrs.lower() and not mod and not re.search(r'text/javascript', attrs, re.I)): continue
    pathlib.Path(f'/tmp/chk_{k}.{"mjs" if mod else "js"}').write_text(body, encoding='utf-8'); k += 1
left = len(re.findall(r'data:image/', h))
print('\n'.join('- ' + x for x in notes)); print(f'- inline scripts saved for syntax check: {k}; remaining "data:image/" occurrences: {left}')
```

## Final reply checklist

- Files delivered (HTML + `icon-64.png` + `icon-192.png`) and the build stamp used
- Any remaining `data:image/` occurrences and what they are
- Upload instructions (one commit) and the icon URL to open afterwards
- Whether the icon is real, new, or a placeholder
