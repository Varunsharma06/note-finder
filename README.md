**STUDIO SIX　 /　 02　 /　 INFORMATION RETRIEVAL

# Note Finder

Search notes by keyword, rank matching passages and trace results to their original line numbers.

**[Launch live demo ↗](https://varunsharma06.github.io/note-finder/)**　 ·　 [View source](./index.html)　 ·　 [All six projects](https://github.com/Varunsharma06)

[![Note Finder dashboard showing the editable example and calculated results](./preview.svg)](https://varunsharma06.github.io/note-finder/)

## Try it

Paste one passage per line and search for `cosine similarity`. Select **Find passages**.

**Expected result**　Lines 2 and 4 match both terms. Replace the query with `retrieval` to isolate line 3.

## How it works

The search counts distinct, case-insensitive whole-word matches and returns up to six passages. Ties keep the original order. It does not infer synonyms or generate answers.

## Run locally

Download [index.html](./index.html) and open it in a modern browser. The calculation runs locally. Refresh to restore the example. The navigation links open the other Studio Six tools online.

---

Built with **HTML**, **CSS** and **JavaScript**　 ·　 [Varunsharma06](https://github.com/Varunsharma06)
