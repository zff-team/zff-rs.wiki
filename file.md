## Data section
### File type: Directory
no data section.

### File type: File
This file contains only the data of this file.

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