# Zff files

Files under Zff are categorized into 4 different types:

- Files
- directories
- Symbolic links
- Hard links

Under Zff, all extracted metadata for the individual files is stored in the file header.

The metadata regarding the dump (process) of the respective file is stored in the file footer.

The actual user data is then located between the file header and file footer. How the user data is stored, can be taken from the [Data section](#Data-section).

## Data section

### File type: Directory

no data section. 

### File type: File

This file contains only the data of this file. The data are chunked.

### File type: Symlink

| Name                |      Type               | Length in bytes         | description                                       |
|---------------------|:-----------------------:|:-----------------------:|:--------------------------------------------------|
| Chunk header		  | Chunk header object     | Variable                | The chunk header for this symlink.				  |
| Path to linked file | String                  | Variable                | The path to the file where this symlink links to. | 

### File type: hardlink

| Name                |      Type               | Length in bytes         | description                                               |
|---------------------|:-----------------------:|:-----------------------:|:----------------------------------------------------------|
| Chunk header		  | Chunk header object     | Variable                | The chunk header for this hardlink.				          |
| file number         | uint64                  | 8                       | contains the file number to the file of the parent object | 


![General layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zffv2/zff_v2_file_layout.png)