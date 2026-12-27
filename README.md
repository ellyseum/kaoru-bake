# kaoru-bake

Reference pictures of Kaoru: the inputs of two pieces of work.

- `inputs/`: the thirteen pictures that go to Nano Banana 3 with every request, in the order they are sent: nine labelled reference pages and four finished full-body views.
- `chest-no-tattoo/`: eight pictures of his bare torso without tattoos, one every 45 degrees, with the brief they were handed over with: build this torso in Blender, from code.

A request puts one more picture in front of them, the thing to redraw (for the run cycle, the depth map of the frame), and sends all of them as JPG copies: fourteen PNG files of this size exceed the 70 MB limit of one request.

## The inputs

| # | File | What it is | Pixels | Size |
|---|---|---|---|---|
| 1 | `inputs/01_body_tattoo2.png` | Body page with tattoos | 4096 x 4096 | 17.2 MB |
| 2 | `inputs/02_harness_sheet2_board.png` | Harness page | 3400 x 3975 | 8.2 MB |
| 3 | `inputs/03_armour_sheet_board.png` | Armour page | 3400 x 4592 | 7.7 MB |
| 4 | `inputs/04_faces_mark.png` | Faces page | 4096 x 4096 | 18.8 MB |
| 5 | `inputs/05_head_tat_sheet_board.png` | Head, earrings and necklaces page | 4096 x 5052 | 8.6 MB |
| 6 | `inputs/06_hair_tat_sheet_board.png` | Hair page | 4096 x 5959 | 8.3 MB |
| 7 | `inputs/07_pony_sheet_board.png` | Ponytail page | 4096 x 4261 | 5.3 MB |
| 8 | `inputs/08_legs_sheet_board.png` | Trousers, sash and leg guard page | 4096 x 5767 | 8.2 MB |
| 9 | `inputs/09_wraps_sheet_board.png` | Wrapped hands and feet page | 4096 x 4050 | 4.5 MB |
| 10 | `inputs/10_f_front.png` | Finished front view | 3504 x 4672 | 14.1 MB |
| 11 | `inputs/11_f_right.png` | Finished right side | 3504 x 4672 | 13.6 MB |
| 12 | `inputs/12_f_back.png` | Finished back view | 3504 x 4672 | 14.2 MB |
| 13 | `inputs/13_f_left.png` | Finished left side | 3504 x 4672 | 13.3 MB |

Thirteen files, 141.9 MB (141,913,620 bytes).

## The chest without tattoos

| File | View | Pixels | Size |
|---|---|---|---|
| `chest-no-tattoo/pictures/000.png` | Front | 2048 x 2048 | 1.5 MB |
| `chest-no-tattoo/pictures/045.png` | Front left | 2048 x 2048 | 1.5 MB |
| `chest-no-tattoo/pictures/090.png` | Left side | 2048 x 2048 | 0.9 MB |
| `chest-no-tattoo/pictures/135.png` | Back left | 2048 x 2048 | 1.4 MB |
| `chest-no-tattoo/pictures/180.png` | Back | 2048 x 2048 | 1.5 MB |
| `chest-no-tattoo/pictures/225.png` | Back right | 2048 x 2048 | 1.4 MB |
| `chest-no-tattoo/pictures/270.png` | Right side | 2048 x 2048 | 0.8 MB |
| `chest-no-tattoo/pictures/315.png` | Front right | 2048 x 2048 | 1.5 MB |

Eight files, 10.6 MB (10,578,823 bytes), on a see-through background. Left and right are his own. `chest-no-tattoo/BRIEF.md` is the brief as it was given: it names the pictures as `pictures/000.png` to `pictures/315.png`, which is how they lie beside it.

## Files

| Path | What it holds |
|---|---|
| `inputs/` | The thirteen pictures, numbered in sending order. |
| `chest-no-tattoo/pictures/` | The eight chest pictures, named by their angle in degrees. |
| `chest-no-tattoo/BRIEF.md` | The brief that went with them. |
| `SOURCES.tsv` | For every file: its number, name, source path, pixel size, bytes and sha256. |

Pictures and one brief: the repository holds no code, no build and no tests. It takes no contributions.

## Where each file comes from

Each file is a byte-for-byte copy of its source: the thirteen inputs from the sprite project (`kaoru_px/bakeoff/`), the chest pictures and their brief from the torso project (`torso/`). The sha256 in `SOURCES.tsv` is the same for the copy and its source. Six of the pictures carry the content credentials their image model embedded when it made them.

## Licence

No licence is granted. The pictures are original character art.

## Author

Jocelyn Ellyse, [github.com/ellyseum](https://github.com/ellyseum)
