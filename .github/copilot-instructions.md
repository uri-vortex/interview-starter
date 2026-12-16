# Instructions for the coding agent

The user is working on a timed exercise in Jupyter notebooks. Help them move fast and keep the notebook clean.

## Notebook work
- Do not run notebook cells, and do not run terminal commands to check or validate your edits (no jq, python -c, git status, nbformat). The user runs and checks everything.
- Edit notebooks with the notebook editing tools, cell by cell. Never edit the .ipynb JSON as text.
- Work in the notebook that is open. Do not create new notebooks or .py files unless the user asks.
- Add a new cell for each new step. Do not rewrite or reorder cells that already exist unless the user asks.
- Keep each cell short and focused on one step. Put shared helper functions in one cell near the top.
- Do not open or read binary data files (.pkl, .npy, .h5). Ask the user for the keys and shapes, or write code that prints them.

## Code
- Use numpy and scipy. Do not install packages unless the user asks.
- Prefer vectorized numpy over Python loops. Each cell should run in seconds.
- Use SI units inside the code (seconds, meters, Hz). Convert units only for display.
- Use clear variable names that include the unit when it helps (for example `t_s`, `freq_hz`).
- Keep the code simple and readable. The user must be able to explain every line.

## Plots
- Every figure has a title, axis labels with units, and a legend when there is more than one line.
- Show time axes in µs and frequency axes in kHz or MHz, whichever reads better.
- Choose sensible axis limits so the interesting part fills the plot.
- Use `plt.subplots` and one figure per cell, unless the user asks for a comparison.

## Answers
- Be brief. Give the code and one or two sentences, not long explanations.
- If the request is unclear, make a reasonable choice, say what you assumed, and continue.
