# PixelMorph

A desktop app that rearranges the pixels of an image by brightness.

![Original photo and the three PixelMorph sorting modes](screenshots/modes.jpg)

*Top: original, vertical. Bottom: horizontal, global brightness.*

## Run

```bash
git clone https://github.com/mertefekurt/pixelmorph.git
cd pixelmorph
python -m pip install -r requirements.txt
python main.py
```

Load an image, choose a sorting method, and save the result as PNG, JPEG, or BMP.

## Sorting methods

| Method | What it does |
| --- | --- |
| Vertical | Sorts each column from dark to light |
| Horizontal | Sorts each row from dark to light |
| Global brightness | Sorts every pixel in the image together |

Brightness is the sum of the red, green, and blue values. Sorting runs in a background thread so the window stays responsive.

## Code

- [image_processor.py](image_processor.py): sorting with NumPy
- [ui_elements.py](ui_elements.py): PyQt5 window
- [image_loader.py](image_loader.py) and [image_saver.py](image_saver.py): file dialogs
