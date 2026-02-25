# Problem Solving with Python — Chapter 11: Discover Driving Directions

This repository contains the chapter and active-learning exercise code associated with this chapter in the book *Problem Solving with Python: Using Computational Thinking in Everyday Life* by Michael D. Smith (2026), which is available from [MIT Press](https://mitpress.mit.edu/9780262383677/problem-solving-with-python/) and [Amazon](https://www.amazon.com/Problem-Solving-Python-Computational-Thinking/dp/0262552841/).

## Getting started

You will need:

- an integrated development environment (IDE)
- Python 3.10 or newer
- `pip` (usually included with Python)

If you need help getting started with an IDE, please read [my short introduction to "Understanding and Selecting an IDE"](https://ctps.io/select_ide.html).

## Cloning this repository

If you're using GitHub Codespaces, click the green "Code" button on this repo's page, select the tab "Codespaces," and click the "Create codespace on main."

Otherwise, in your IDE's terminal window, type the following commands:

```bash
git clone https://github.com/pswp-book/chap11.git
cd chap11
```

## (Optional) Create and activate a virtual environment

```bash
python -m venv .venv
# Windows
.\.venv\Scripts\activate
# macOS/Linux
source .venv/bin/activate
```

## Install dependencies

```bash
pip install -r requirements.txt
```

If there is no file `requirements.txt`, the code in this repository uses only the Python standard library.

## Reporting issues

If you find a problem in this chapter’s code (typo, bug, or mismatch with the book):

1.  Check the issues for this repo to see if it’s already reported.

2.  Open a new issue and include:
    *   The chapter number and section title (e.g., “Chapter 5, The game loop”)
    *   The filename, line number(s), and a short description of the problem.
    *   If something's wrong with the code's execution, please describe how you ran the program and the exeuction result.

## Short description of the repo's files

`pin.py`: Definition of our Pin data type. Run by itself, it runs some tests.

`maze.py`: Definition of our Maze data type. Run by itself, it runs some tests.

`city.py`: Definition of the CitySqGrid data type. Run by itself, it runs some
tests.

`walk.py`: A simple script that allows us to direct a walk around a city.

`dogwalk.py`: An implementation of a self-avoiding random walk.

`sim.py`: An implementation of a self-avoiding random walk simulation that
invokes `dogwalk` on a specified square-grid city for a specified number
of trials.

`wander.py`: A version of `dogwalk.py` with pins in the city map.

`directions0.py`: A first start at actual driving directions.

`directions-dfs.py`: A depth-first-search (dfs) approach that produces driving
directions.

`directions-bfs.py`: A breadth-first-search (bfs) approach that produces
directions that take the shortest path from start to goal.

`ale*.py`: Starter code for select ALEs.
