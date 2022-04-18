# General layout Zff version 1

Each Zff container (Yes ... internally, Zff can definitely be called a container, which holds data) always contains a main header.

Each Zff container can be split into individual segments (or individual files) - or everything can be packed together into a single file. Either way - each of these files (even if the Zff container consists of only a single segment) has a segment header and a segment footer.
The main header is always located right at the beginning of the first segment.

At the beginning of each segment there is a segment header and at the end of each segment there is a segment footer (exception: the first segment, which contain the main header).

Below you can see a representation of a non-split Zff container:

![Zff general layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zff_general_layout.png?raw=true)

Below you can see a representation of a segmented container:

![Zff general layout splitted](https://github.com/ph0llux/zff/blob/gh-pages/assets/zff_general_layout_splitted.png?raw=true)

Between the respective segment header and segment footer lies the chunked data, as shown in the following figure:

![Chunked data layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/chunked_data_layout.png?raw=true)

## Header layouts
The [main header](#main-header-layout) contains several other headers (e.g. a compression header, a description header, ...). Each header starts with some magic bytes, followed by the header length and the header version.
You can take a look at the [Header section](https://github.com/ph0llux/zff/wiki/Zff-header-layout), if you are interested.

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)