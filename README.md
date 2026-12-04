# CS Fundamentals 2026 · Tohoku University

Practice files for the course **CS Fundamentals**.
Each lecture has its own folder. You get the files with Git.

Course page: <https://cs2026-tohoku.vercel.app>

## What is in this repository

| Folder | Lecture | What you do |
|---|---|---|
| [`lecture_02/`](lecture_02/) | L2 · Python basics and Git | A practice notebook and Mai's tool, `week_hours.py` |

Each new lecture adds a new folder.

## Get the files (one time)

1. Open VS Code. Open the terminal: **View → Terminal**.
2. Go to the folder for your course work. Then clone this repository:

   ```bash
   git clone <REPOSITORY-URL>
   ```

3. **File → Open Folder** → open the new folder `cs2026-tohoku`.
4. Open `lecture_02/L02_python_I.ipynb`. Run the first code cell. It sets up Git for `git pull`.

## Get new exercises (before each lecture)

1. Commit your work first.
2. In the terminal, in the folder `cs2026-tohoku`:

   ```bash
   git pull
   ```

The new lecture folder comes in. Your commits stay.

## Three rules

| ✓ Do | ✗ Do not |
|---|---|
| Work only in the folder of the lecture. | Do not make files or folders for lectures that did not start yet. |
| Commit your work before `git pull`. | Do not run `git init` in this folder. It is already a Git repository. |
| Write a message that says what the change does. | Do not write messages like `update` or `fix`. |

Your commits stay on your computer. You cannot push to this repository, and you do not need to.

## Lecture 2 · Python basics and Git

| Step | File | What you do |
|---|---|---|
| 1 | [`L02_python_I.ipynb`](lecture_02/L02_python_I.ipynb), parts 1–8 | Python basics: predict, run, fix |
| 2 | Part 9 of the notebook | Your first commit |
| 3 | [`week_hours.py`](lecture_02/week_hours.py) | Fix the bug, then commit |

**Your first commits**

1. Save the notebook with your answers. Open **Source Control** (`Ctrl+Shift+G`).
2. Click the file: read the diff. Red = removed, green = added.
3. Click **+** to stage the file. Write a message. Click **Commit**.

| ✗ Bad message | ✓ Good message |
|---|---|
| `update` | `Add L2 practice answers` |
| `fix` | `Fix week_hours: add all shifts` |

## Problems?

| You see | Do this |
|---|---|
| `Make sure you configure user.name` | Run `git config --global user.name "Your Name"` and `git config --global user.email "you@example.com"` |
| `Your local changes would be overwritten` | Commit your work. Then run `git pull` again. |
| `Need to specify how to reconcile divergent branches` | Run the first code cell of the L2 notebook. Then run `git pull` again. |
| Something else | Copy the **last line** of the error. Send it to the lecturer. |
