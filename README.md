# kaoru-bake

The thirteen reference pictures of Kaoru that go to Nano Banana 3 with every request, in the order they are sent: nine labelled reference pages and four finished full-body views.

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

## Files

| Path | What it holds |
|---|---|
| `inputs/` | The thirteen pictures, numbered in sending order. |
| `SOURCES.tsv` | For every picture: its number, name, source path, pixel size, bytes and sha256. |

Pictures only: the repository holds no code, no build and no tests. It takes no contributions.

## Where each file comes from

Each file is a byte-for-byte copy of its source in the sprite project (`kaoru_px/bakeoff/`). The sha256 in `SOURCES.tsv` is the same for the copy and its source. Six of the pictures carry the content credentials their image model embedded when it made them.

## Licence

No licence is granted. The pictures are original character art.

## Author

Jocelyn Ellyse, [github.com/ellyseum](https://github.com/ellyseum)
