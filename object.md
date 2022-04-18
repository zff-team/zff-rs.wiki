Zff containers contain one or more objects as of version 2.

There are two different types of objects: Physical and logical.
A physical object can contain a physical dump, a logical object can contain a logical dump (e.g. one or more folder structures).
A Zff container can contain several such objects.
An example: There is a mobile device with an internal storage, which can be dumped physically, additionally there is an SD card, which can also be dumped physically and a SIM card, from which the dump tool extracts a logical folder structure.
For this, either three different Zff containers could be created, which then contain the respective dump - or only one single Zff container, which contains 3 objects with the respective dump (that would be 2 physical and one logical object).

## Physical objects

Both types of objects start with a header object, which contains basic meta information.

In the case of a physical object, the actual dump then follows in the form of chunks.
This is followed by an object footer, which contains metadata relating to the dump process.

![Physical object layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_physical_object_layout.png)

## Logical objects

Logical objects also start with an object header (this is an identical header to that of physical objects).

This is followed by individual (Zff) files. The original folder structure is ensured by the corresponding parent file numbers in the respective file headers.

Finally, an object footer follows again. However, this differs from that of a physical dump.

![Logical object layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_logical_object_layout.png)

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)