# UNO Game

A desktop UNO-style card game built with Python, Tkinter and Pillow.

## Requirements
- Python 3.10 or newer
- Tkinter (included with most standard Python installations)
- Pillow

## Run locally

```bash
python -m pip install -r requirements.txt
python Uno.py
```

The card image assets are stored in the repository root and loaded using relative paths. Run the program from the repository root so the assets can be found.

## Notes
This is a desktop GUI project. The game window uses Tkinter and requires a graphical desktop session; it is not intended to run in a headless server environment.
