---
name: new-lesson
description: Create the next lesson of the Git Visual Guide from the lesson 04 template. Use when asked to add, write or create a lesson.
argument-hint: "[lesson number or git command]"
---

# Add a lesson

Lesson to write: `$ARGUMENTS`. If empty, take the first ⬜ row in `CURRICULUM.md`.

## 1. Find where the story stands

- Read `CURRICULUM.md` for the topic and animation idea.
- Read the previous lesson in `lessons/`. Note the end state: files and their states, commits (hash, message, author), branches, remotes.
- The new lesson starts from exactly that state. If it needs something that does not exist yet, create it in a step of this lesson (or say in the intro who else did it, as lesson 05 does with Ravi).

## 2. Write the lesson

- Copy `lessons/04-git-add-commit.html` to `lessons/NN-command-name.html`.
- Keep it one self-contained file: no build step, no dependencies.
- Update the `<title>`, header badge and heading.
- Keep the four sections: big idea, watch it happen, try it yourself (with cheat sheet), quick check (3 questions).
- The intro says where the previous lesson left off.
- Update the `steps` array and the initial state that `go()` rebuilds. Change the zones if the topic needs a different picture.
- "Try it yourself" must work when run after the previous lesson's commands, in the same folder.

## 3. Link it

- `index.html`: add the file path as the 4th item of the lesson's entry.
- Footer: link to the previous lesson, and to the next one (`../index.html` if it does not exist yet).
- Previous lesson's footer: point its "next" link at the new file.
- `CURRICULUM.md`: mark the row ✅.
- `README.md`: add the file to the project structure tree.

## 4. Check it

- Run the `lesson-reviewer` subagent on the new lesson and fix what it reports.
- Open the lesson in the browser, step through every step forward and back, and check the console for errors.

Then follow `.claude/CLAUDE.md` for committing and pushing.
