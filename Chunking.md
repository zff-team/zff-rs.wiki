# Chunking

As described in the [Zff-layout](https://github.com/ph0llux/zff/wiki/Zff-layout) section, the dumped data will be stored in chunks.
Each chunk consists of a [chunk header](https://github.com/ph0llux/zff/wiki/Zff-layout#chunk-header) and the data section.
A segment stores multiple chunks (depending on the segment size), one after the other.\
The data can be stored compressed and uncompressed and afterwards optionally encrypted. This will be calculated for each chunk separatly. The following flowchart shows the process of choice:
![Chunking Flowchart](https://github.com/ph0llux/zff/blob/gh-pages/assets/chunking.png?raw=true)

These are then simply written one after the other. That means: X bytes are read and chunked - then the next X bytes are read, chunked again and appended to the previous chunk - and so on.

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)