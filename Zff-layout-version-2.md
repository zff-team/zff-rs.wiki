# General layout Zff version 2

Each Zff container (Yes ... internally, Zff can definitely be called a container, which holds data) always contains a main header and a main footer.

Each Zff container can be split into individual segments (or individual files) - or everything can be packed together into a single file. Either way - each of these files (even if the Zff container consists of only a single segment) has a segment header and a segment footer.
The main header is always located right at the beginning of the first segment, the main footer is the last element of the last segment (if there is only one segment, then it logically contains both main header and main footer).

At the beginning of each segment there is a segment header and at the end of each segment there is a segment footer (exceptions: the first and last segment, which contain the main header and main footer, respectively).

Within the segments come the individual objects, which can also be split, if segmented.

Below you can see a representation of a non-split Zff container:

![General layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_general_layout.png)

Below you can see a representation of a segmented container into 2 segments:

![Segmented layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_segment_layout.png)

Below you can see a representation of a segmented container into 4 segments

![Segmented multi layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_segment_layout_multi.png)

The following header versions are used in zff v2:
| Header | version |
|:------:|:-------:|
| Main header | 2 |
| Description header | 2 |
| File header | 1 |
| Object header | 1 |
| Encryption header | 2 |
| PBE header | 2 |
| Compression header | 1 |
| Segment header | 2 |
| Hash header | 2 |
| Chunk header | 1 |

The following footer versions are used in zff v2:
| Footer | version |
|:------:|:-------:|
| Main footer | 1 |
| Segment footer | 2 |
| File footer | 1 |
| Object footer physical | 1 |
| Object footer logical | 1 |

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)