HN Digest — scrapes Hacker News, filters by your tracked topics, and opens the result in your browser.

Arguments: $ARGUMENTS

---

## STEP 0 — PARSE ARGUMENTS

If $ARGUMENTS starts with "remove-topic":
- Extract the comma-separated topics after "remove-topic " (e.g. "remove-topic rust,ai" → ["rust", "ai"])
- Read ~/.claude/hn_digest_topics.txt (one topic per line; treat as empty if file missing)
- Remove those topics (case-insensitive match)
- Write the updated list back (one per line, lowercase)
- Print: "Removed: X. Remaining topics: Y"
- **STOP — do not proceed to scraping.**

Otherwise (empty or comma-separated keywords):
- If $ARGUMENTS is non-empty, parse as comma-separated topics to ADD
- Read ~/.claude/hn_digest_topics.txt (create if missing)
- Merge: lowercase + trim + deduplicate
- Write updated list back
- If topics were added, confirm: "Added: X. Full topic list: Y"
- Proceed to STEP 1.

---

## STEP 1 — LOAD TOPICS

Read ~/.claude/hn_digest_topics.txt. This is your interest list (one topic per line).

Thresholds:
- Post title matches any topic (case-insensitive) → include if **points ≥ 50 OR comments ≥ 50**
- No match → include if **points ≥ 300 OR comments ≥ 300**

---

## STEP 2 — SCRAPE HACKER NEWS

Use the Bash tool to fetch all 5 pages:

```bash
curl -s "https://news.ycombinator.com/"
curl -s "https://news.ycombinator.com/news?p=2"
curl -s "https://news.ycombinator.com/news?p=3"
curl -s "https://news.ycombinator.com/news?p=4"
curl -s "https://news.ycombinator.com/news?p=5"
```

Parse the HTML using this Python snippet (run via Bash):

```python
import re, html as hl

posts = []
seen = set()

for i in range(1, 6):
    with open(f'/tmp/hn{i}.html') as f:
        page = f.read()
    for item_id in re.findall(r'class="athing submission" id="(\d+)"', page):
        if item_id in seen: continue
        seen.add(item_id)
        tm = re.search(
            r'id="' + item_id + r'".*?<span class="titleline"><a href="([^"]*)"[^>]*>(.*?)</a>(?:.*?<span class="sitestr">([^<]*)</span>)?',
            page, re.DOTALL)
        sm = re.search(r'id="score_' + item_id + r'"[^>]*>(\d+)\s+point', page)
        # FIX: HN uses &nbsp; between count and "comments" — match it explicitly
        cm = re.search(r'item\?id=' + item_id + r'"[^>]*>(\d+)(?:&nbsp;|&#160;|\s)+comments?', page)
        if not tm: continue
        url = tm.group(1)
        if url.startswith('item?id='): url = 'https://news.ycombinator.com/' + url
        posts.append({
            'id': item_id,
            'title': hl.unescape(tm.group(2)),
            'url': url,
            'domain': hl.unescape(tm.group(3) or ''),
            'points': int(sm.group(1)) if sm else 0,
            'comments': int(cm.group(1)) if cm else 0,
            'hn_url': f'https://news.ycombinator.com/item?id={item_id}'
        })
```

---

## STEP 2b — FETCH READ TIMES

After collecting all posts that pass filtering (do the filter pass first to avoid fetching articles that won't be shown), fetch each qualifying article URL to estimate read time:

```python
import urllib.request, re, threading

def fetch_read_time(post):
    try:
        import ssl
        ctx = ssl.create_default_context()
        ctx.check_hostname = False
        ctx.verify_mode = ssl.CERT_NONE
        req = urllib.request.Request(post['url'], headers={'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36'})
        with urllib.request.urlopen(req, timeout=8, context=ctx) as r:
            body = r.read().decode('utf-8', errors='ignore')
        # Strip tags, count words
        text = re.sub(r'<[^>]+>', ' ', body)
        text = re.sub(r'&[a-z]+;', ' ', text)
        words = len(text.split())
        minutes = max(1, round(words / 200))
        post['read_time'] = f'~{minutes} min read'
    except:
        post['read_time'] = '? min read'

threads = [threading.Thread(target=fetch_read_time, args=(p,)) for p in high_interest + trending]
for t in threads: t.start()
for t in threads: t.join()
```

Run this after filtering so you only fetch articles that will actually appear in the digest.

---

## STEP 3 — FILTER

Split posts into two buckets:
- **high_interest**: title matches a tracked topic AND (points ≥ 50 OR comments ≥ 50). Tag each with the matching topic(s).
- **trending**: no topic match AND (points ≥ 300 OR comments ≥ 300)

Sort each bucket by points descending.

---

## STEP 4 — GENERATE HTML

Write a fully self-contained HTML file to `~/.claude/hn_digest_output.html`. No external CSS/JS — everything inline.

Design requirements:
- Clean, modern, readable — dark background (#0d1117), light text (#e6edf3), accent orange (#ff6600)
- Responsive single-column layout, max-width 860px, centered
- Header: "HN Digest" title + today's date + "generated at HH:MM IST" timestamp
- Tracked topics shown as pill/chip tags below the header (grey chips, orange text)
- A read-posts toggle bar below topics: "● X read posts hidden [Show]" — clicking Show/Hide toggles visibility of read cards
- Two sections: **🔥 High Interest** then **📈 Trending**
- Each post card:
  - Two checkboxes stacked in the top-right corner: "Mark read" and "Not reading"
  - Title as a bold link (opens article in new tab, color #58a6ff)
  - Source domain in small grey text
  - Stat row: ⬆ N pts · 💬 N comments · 🕐 X min read · Discussion → link
  - For high-interest posts: small orange topic tag(s)
- Read cards (opacity 0.35, green tint) and skipped cards (opacity 0.35, red tint) are both hidden by default
- Two separate toggle bars below topics:
  - "● X read hidden [Show]"
  - "● X skipped hidden [Show]"
- Section empty state: italic grey "Nothing matched today."
- Footer: "Tracked topics: X · Posts scraped: Y · Filtered in: Z"

**JavaScript (inline `<script>` at bottom of body):**

```javascript
const READ_KEY = 'hn_read_titles';
const SKIP_KEY = 'hn_skip_titles';

function getStore(key) {
  try { return new Set(JSON.parse(localStorage.getItem(key) || '[]')); }
  catch { return new Set(); }
}
function saveStore(key, set) {
  localStorage.setItem(key, JSON.stringify([...set]));
}

let showRead = false, showSkip = false;

function applyVisibility() {
  document.querySelectorAll('.card.is-read').forEach(c => { c.style.display = showRead ? '' : 'none'; });
  document.querySelectorAll('.card.is-skip').forEach(c => { c.style.display = showSkip ? '' : 'none'; });
}

function updateBars() {
  const rc = document.querySelectorAll('.card.is-read').length;
  const sc = document.querySelectorAll('.card.is-skip').length;
  const rb = document.getElementById('read-bar');
  const sb = document.getElementById('skip-bar');
  rb.style.display = rc ? 'flex' : 'none';
  sb.style.display = sc ? 'flex' : 'none';
  if (rc) {
    document.getElementById('read-count').textContent = rc + ' read post' + (rc !== 1 ? 's' : '') + ' hidden';
    document.getElementById('read-toggle').textContent = showRead ? 'Hide' : 'Show';
  }
  if (sc) {
    document.getElementById('skip-count').textContent = sc + ' skipped post' + (sc !== 1 ? 's' : '') + ' hidden';
    document.getElementById('skip-toggle').textContent = showSkip ? 'Hide' : 'Show';
  }
}

function toggleRead() { showRead = !showRead; applyVisibility(); updateBars(); }
function toggleSkip() { showSkip = !showSkip; applyVisibility(); updateBars(); }

function markRead(cb) {
  const card = cb.closest('.card'), title = card.dataset.title;
  const read = getStore(READ_KEY);
  if (cb.checked) {
    read.add(title); card.classList.add('is-read');
    // uncheck skip if both were checked
    const skipCb = card.querySelector('.skip-cb');
    if (skipCb && skipCb.checked) {
      skipCb.checked = false;
      const skip = getStore(SKIP_KEY); skip.delete(title); saveStore(SKIP_KEY, skip);
      card.classList.remove('is-skip');
    }
  } else {
    read.delete(title); card.classList.remove('is-read');
  }
  saveStore(READ_KEY, read);
  if (!showRead && cb.checked) card.style.display = 'none';
  updateBars();
}

function markSkip(cb) {
  const card = cb.closest('.card'), title = card.dataset.title;
  const skip = getStore(SKIP_KEY);
  if (cb.checked) {
    skip.add(title); card.classList.add('is-skip');
    // uncheck read if both were checked
    const readCb = card.querySelector('.read-cb');
    if (readCb && readCb.checked) {
      readCb.checked = false;
      const read = getStore(READ_KEY); read.delete(title); saveStore(READ_KEY, read);
      card.classList.remove('is-read');
    }
  } else {
    skip.delete(title); card.classList.remove('is-skip');
  }
  saveStore(SKIP_KEY, skip);
  if (!showSkip && cb.checked) card.style.display = 'none';
  updateBars();
}

document.addEventListener('DOMContentLoaded', () => {
  const read = getStore(READ_KEY), skip = getStore(SKIP_KEY);
  document.querySelectorAll('.card').forEach(card => {
    const t = card.dataset.title;
    if (read.has(t)) { card.classList.add('is-read'); const cb = card.querySelector('.read-cb'); if (cb) cb.checked = true; }
    if (skip.has(t)) { card.classList.add('is-skip'); const cb = card.querySelector('.skip-cb'); if (cb) cb.checked = true; }
  });
  updateBars(); applyVisibility();
});
```

**CSS additions:**
```css
.card.is-read { opacity: 0.35; }
.card.is-skip { opacity: 0.35; }
.cb-group { position: absolute; top: 10px; right: 12px; display: flex; flex-direction: column; gap: 4px; align-items: flex-end; }
.cb-wrap { display: flex; align-items: center; gap: 4px; cursor: pointer; }
.cb-wrap span { font-size: 11px; color: #484f58; user-select: none; }
.read-cb { accent-color: #3fb950; cursor: pointer; }
.skip-cb { accent-color: #f85149; cursor: pointer; }
#read-bar, #skip-bar { display: none; align-items: center; gap: 10px; margin-top: 8px; font-size: 13px; color: #8b949e; }
.bar-toggle { color: #58a6ff; cursor: pointer; text-decoration: underline; background: none; border: none; font-size: 13px; padding: 0; }
```

Each card must have:
- `data-title="ESCAPED_TITLE"` on the `.card` div
- `position: relative` on `.card`
- This HTML inside (top-right corner):
```html
<div class="cb-group">
  <label class="cb-wrap"><input type="checkbox" class="read-cb" onchange="markRead(this)"> <span>Mark read</span></label>
  <label class="cb-wrap"><input type="checkbox" class="skip-cb" onchange="markSkip(this)"> <span>Not reading</span></label>
</div>
```

---

## STEP 5 — OPEN IN BROWSER

```bash
open ~/.claude/hn_digest_output.html
```

Confirm: "Done — opened HN Digest in your browser. X high-interest posts, Y trending."
