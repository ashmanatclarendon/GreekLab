# Greek Lab

A reading course in Classical Attic Greek: 41 lessons, one a day, with spaced review.

## What goes where

All six files sit **side by side at the top level of the repository**. There are **no folders**.

```
index.html
sw.js
manifest.webmanifest
icon-192.png
icon-512.png
apple-touch-icon.png
README.md   (optional)
```

## Publishing an update

1. Replace `index.html` with the new version (keep the name `index.html`).
2. Commit.

Phones pick up the new version the next time the app is opened with a connection.
`sw.js` does not need to change for lesson updates. Change the `V` line in `sw.js` only if you replace the icons.

## Rule for new lessons

Only ever **add lessons at the end**. Progress is stored by lesson number, so inserting or reordering lessons would scramble learners' progress.
