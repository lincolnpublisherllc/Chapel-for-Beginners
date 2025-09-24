README (outside the ZIP)

What I extracted

All code-looking blocks across the manuscript, including full programs, short examples, “worked examples,” mini-projects, and exercise starters.

Chapters are kept separate so you can browse or import by section.

How it’s organized

Folder per chapter: chapter_01, chapter_02, … up to the last chapter found in the file.

Filenames:

If the snippet declared a filename in a comment (for example // hello.chpl), I used that.

Otherwise I generated: chapter_##_snippet_##.chpl.

If a filename appeared more than once in the same chapter, I kept them unique by appending __1, __2, etc.

A machine-readable MANIFEST.json sits at the root of the ZIP with each file’s chapter, original chapter title, filename, and line count.

Quick stats

Total code files: 347

Every file uses the .chpl extension

Files are grouped by their chapter to match the text flow in Chapel for Beginners. 

Chapel for Beginners

Notes and assumptions

Extraction relied on code heuristics (things like proc, var, writeln(...), forall, // comments, braces, and semicolons). This captures full programs and the short in-line demos the book uses.

When the manuscript shows partial “skeletons” in exercises, those are included as-is so you have starting points.

If the same sample name appears more than once in a chapter (for example multiple sandbox.chpl variations), you’ll see suffixed versions (sandbox__1.chpl, sandbox__2.chpl) to avoid collisions.

What you can do next

Unzip and open a chapter folder to run examples in order.

Use MANIFEST.json to script batch runs or search by filename/title.

If you prefer a CSV manifest or want me to flatten everything into a single folder, say the word and I’ll produce it right away.
