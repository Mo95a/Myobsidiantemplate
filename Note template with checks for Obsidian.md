---
id:
title:
author:
date:
time:
timezone: Europe/Copenhagen
dateCreated:
dateUpdated:
type:
---


## Properties check

````markdown


```dataviewjs
// Checks THIS note's properties (frontmatter) against one shared list.
// Status is computed, so it can never be out of date with the values.
const REQUIRED     = ["id", "title", "author", "date", "time", "timezone", "dateCreated", "dateUpdated", "type"];
const DATE_KEYS    = ["date", "dateCreated", "dateUpdated"];   // must be real dates for date calculations
const PLACEHOLDERS = ["", "not documented"];                    // values that count as Missing

const page = dv.current();
const raw = page.file.frontmatter ?? {};
const simplify = (key) => key.toLowerCase().replace(/[^0-9\p{L}]/gu, "");   // "author:" -> "author"

const rows = REQUIRED.map((key) => {
  if (!(key in raw)) {
    const lookalike = Object.keys(raw).find((k) => simplify(k) === simplify(key));
    return lookalike
      ? [key, String(raw[lookalike] ?? ""), `⚠️ Written as \`${lookalike}\`. Rename the property to \`${key}\``]
      : [key, "", "Missing"];
  }
  const text = String(raw[key] ?? "").trim();
  if (PLACEHOLDERS.includes(text.toLowerCase())) return [key, text, "Missing"];
  if (DATE_KEYS.includes(key) && !dv.luxon.DateTime.isDateTime(page[key])) {
    return [key, text, "⚠️ Not a date. Write it as 2026-12-10T12:57:00+01:00"];
  }
  return [key, text, "✅"];
});

const ok = rows.filter((row) => row[2] === "✅").length;
dv.paragraph(`${ok} of ${REQUIRED.length} properties documented`);
dv.table(["Property", "Value", "Status"], rows);
```
````

## Tasks

````markdown

```dataviewjs
// Progress of the checkboxes in THIS note, counted from the note's own task lines.
// Tick boxes as usual (- [ ] / - [x]); the bar updates when Dataview refreshes.
const tasks = dv.current().file.tasks;
const total = tasks.length;
const done = tasks.where((task) => task.completed).length;
const percent = total === 0 ? 0 : Math.round((done / total) * 100);

const label = document.createElement("div");
label.textContent = total === 0
  ? "No checkboxes in this note yet. Write tasks as - [ ] task"
  : `${done} of ${total} tasks completed (${percent} %)`;
label.style.cssText = "color: var(--text-muted); font-size: 0.85em; margin-bottom: 4px;";

const track = document.createElement("div");
track.style.cssText = "background: var(--background-modifier-border); height: 6px; border-radius: 999px; overflow: hidden;";
const fill = document.createElement("div");
fill.style.cssText = `background: var(--interactive-accent); height: 100%; width: ${percent}%;`;
track.appendChild(fill);

dv.container.append(label, track);
```

````

- [ ] 
