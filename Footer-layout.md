This area contains the appropriate structure of the footers.

## Magic bytes

Each footer (even if each is embedded in another) starts with a sequence of magic bytes. The following table shows you which footer starts with which magic bytes:

| Magic bytes | footer type |
|:-----------:|:-----------:|
| 0x7A66664D  | [Main footer](#main-footer) |
| 0x7A666646  | [Segment footer](#segment-footer) |
| 0x7a666650  | [Physical object footer](#physical-object-footer) |
| 0x7A66664C  | [Logical object footer](#logical-object-footer) |
| 0x7A666649  | [File footer](#file-footer) |
| 0x7a666636  | [Virtual object footer](#virtual-object-footer) |
| 0x7a666637  | [Virtual File footer](#virtual-file-footer) |

## Main footer

The main footer contains several informations about the zff container and is the "starting point" of your container.

### Version 2

| Name                	         | Type              | Length in bytes               | optional 			   | description                                                                  |
| -------------------------------|:-----------------:|:-----------------------------:|:-----------------------:|:---------------------------------------------------------------------------- |
| Magic bytes         	         | 0x7A66664D        | 4                             |         			 	   | Start value to identify the footer.                                          |
| Footer length       	         | uint64            | 8                             |          			   | The length of the footer in bytes, beginning with the number of magic bytes. |
| Footer version      	         | uint8             | 1                             |          			   | The footer version.                                                          |
| Number of segments  	         | uint64            | 8                             |          			   | The number of segments in this zff container.                                |
| ObjectHeader (BTreeMap)        | \<uint64,uint64\> | \<Number of headers\> * 2 * 8 |		    		       | Sorted Hashmap of the object-number and the segment number where the appropriate object header could be found. |
| ObjectFooter (BTreeMap)        | \<uint64,uint64\> | \<Number of headers\> * 2 * 8 |		    		       | Sorted Hashmap of the object-number and the segment number where the appropriate object footer could be found. |
| Chunk header maps (BTreeMap)   | \<uint64,u64\> | \<Number of Maps\>  * 2 * 8 |                         | Sorted Hashmap of the chunk header map offsets. Contains the highest Chunk number of the chunk header map and the appropriate segment number. |
| Chunk samebytes maps (BTreeMap)      | \<uint64,uint64\>  | \<Number of Maps\> * 8 * 2  |                         | Sorted Hashmap of the samebytes map offsets. Contains the highest Chunk number of the samebytes map and the appropriate segment number. |
| Chunk deduplication maps (BTreeMap)      | \<uint64,uint64\>  | \<Number of Maps\> * 8 * 2  |                         | Sorted Hashmap of the duplicated chunks map offsets. Contains the highest Chunk number of the duplicated chunks map and the appropriate segment number. Note that this map may be empty (deduplication is just an optional feature at cost of dump time). |
| Description notes    	         | String            | variable                      | :ballot_box_with_check: | Some notes which can optionally added to the main footer / Zff image. This field uses the identifier "dn". See [how to handle fields with an identifier](https://github.com/ph0llux/zff/wiki/Encoding#how-to-handle-fields-with-an-identifier) for more details. |
| Footer start offset  	         | uint64            | 8                             |          			   | Offset of this segment, where the footer starts.                             |

## Segment footer

The segment footer contains all offsets for the appropriate chunks, object header and object footer.

### Version 3

| Name              			   | Type               | Length in bytes             | description |
|----------------------------------|:------------------:|:---------------------------:|:------------|
| Magic bytes       			   | 0x7A666646         | 4                           | Start value to identify the footer. |
| footer length     			   | uint64             | 8                           | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version    			   | uint8              | 1                       	  | The footer version. |
| length of segment 			   | uint64             | 8                           | The length of the segment in bytes (including the length of the segment header, main header and main footer). |
| ObjectHeader offsets (BTreeMap)  | \<uint64,uint64\>  | \<Number of headers\> * 2 * 8 | Sorted Hashmap of the object-number and the offset where the appropriate object header could be found. |
| ObjectFooter offsets (BTreeMap)  | \<uint64,uint64\>  | \<Number of footers\> * 2 * 8 | Sorted Hashmap of the object-number and the offset number where the appropriate object footer could be found. |
| chunk header map	(BTreeMap)     | \<uint64, bytes\> | \<Number of offsets\> * 2 * 8 | Sorted (by chunk numbers) Hashmap of the chunk header maps offsets. Contains the highest Chunk number of the chunk header map and the appropriate offset of the table.|
| chunk samebytes map	(BTreeMap) | \<uint64, uint64\> | \<Number of offsets\> * 8     | Sorted (by chunk numbers) Hashmap of the samebytes maps offsets. Contains the highest Chunk number of the samebytes map and the appropriate offset of the table.|
| chunk dedup map	(BTreeMap)     | \<uint64, uint64\> | \<Number of offsets\> * 8     | Sorted (by chunk numbers) Hashmap of the duplicated chunks maps offsets. Contains the highest Chunk number of the deduplication chunk map and the appropriate offset of the table.|
| First chunk number in segment    | uint64             | 8                           | Represents the first chunk number which this segment contains. |
| footer offset     			   | uint64             | 8                           | The offset where the segment footer starts. |


## Physical object footer

The object footer contains all offsets for the appropriate chunks.

### Version 2

| Name                        | Type         | Length in bytes         | description |
|-----------------------------|:------------:|:-----------------------:|:------------|
| Magic bytes                 | 0x7a666650   | 4                       | Start value to identify the footer. |
| footer length               | uint64       | 8                       | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version              | uint8        | 1                       | The footer version. |
| object number               | uint64       | 8                       | The appropriate object number |
| encryption flag             | uint8        | 1                       | The encryption flag. 0 if the data is not encrypted, 1 if the data is encrypted. |
| Acquisition start timestamp | uint64       | 8                       | Contains the UNIX timestamp of the start of the acquisition. |
| Acquisition end timestamp   | uint64       | 8                       | Contains the UNIX timestamp of the end of the acquisition. |
| length of data              | uint64       | 8                       | The length of the image (uncompressed, unencrypted) in bytes. |
| First chunk number          | uint64       | 8                       | The first chunk number, used for this object. |
| Number of chunks            | uint64       | 8                       | Number of chunks for this object. |
| hash header v2              | object       | var                     | The appropriate HashHeader version 2 for this image. |

### encrypted variant

| Name                                             | Type             | Length in bytes           | description |
|--------------------------------------------------|:----------------:|:-------------------------:|:------------|
| Magic bytes                                      | 0x7a666650       | 4                         | Start value to identify the footer. |
| footer length                                    | uint64           | 8                         | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version                                   | uint8            | 1                         | The footer version. |
| object number                                    | uint64           | 8                         | The appropriate object number |
| encryption flag                                  | uint8            | 1                         | The encryption flag. 0 if the data is not encrypted, 1 if the data is encrypted. |
| encrypted data blob                              | bytes            | variable                  | encrypted data blob, can be decrypted by the appropriate key (of the object header). |

## Logical object footer

The object footer contains all offsets (or startpoints) for the appropriate chunks.

### Version 2

| Name                                               | Type             | Length in bytes           | description |
|----------------------------------------------------|:----------------:|:-------------------------:|:------------|
| Magic bytes                                        | 0x7A66664C       | 4                         | Start value to identify the footer. |
| footer length                                      | uint64           | 8                         | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version                                     | uint8            | 1                         | The footer version. |
| object number                                      | uint64           | 8                         | The appropriate object number |
| encryption flag                                    | uint8            | 1                         | The encryption flag. 0 if the data is not encrypted, 1 if the data is encrypted. |
| Acquisition start timestamp					     | uint64           | 8                         | Contains the UNIX timestamp of the start of the acquisition. |
| Acquisition end timestamp   					     | uint64           | 8                         | Contains the UNIX timestamp of the end of the acquisition. |
| Root directory filenumbers                         | uint64 Array     | number of files * 8       | Contains an array/vector of filenumbers, which lies in the root directory of this logical container |
| BTreeMap: \<Filenumber, FileHeader segment number\> | \<uint64, uint64\> | \<Number of footers\> * 2*8 | Contains the segment number, where you will find the appropriate FileHeader. The map has to be stored sorted by keys (filenumbers).|
| BTreeMap: \<Filenumber, FileHeader offsets\>        | \<uint64, uint64\> | \<Number of offsets\> * 2*8 | Contains all offsets (of the appropriate segments) of the start values of the file headers . The map has to be stored sorted by keys (filenumbers). |
| BTreeMap: \<Filenumber, FileFooter segment number\> | \<uint64, uint64\> | \<Number of footers\> * 2*8 | Contains the segment number, where you will find the appropriate FileFooter. The map has to be stored sorted by keys (filenumbers). |
| BTreeMap: \<Filenumber, FileFooter offsets\>        | \<uint64, uint64\> | \<Number of offsets\> * 2*8 | Contains all offsets (of the appropriate segments) of the start values of the file footers. The map has to be stored sorted by keys (filenumbers). |

## virtual object footer

### Version 1

| Name                                               | Type             | Length in bytes           | description |
|----------------------------------------------------|:----------------:|:-------------------------:|:------------|
| Magic bytes                                        | 0x7a666636       | 4                         | Start value to identify the footer. |
| Footer length                                      | uint64           | 8                         | The length of the footer in bytes, beginning with the number of magic bytes. |
| Footer version                                     | uint8            | 1                         | The footer version. |
| Object number                                      | uint64           | 8                         | The appropriate object number |
| encryption flag                                    | uint8            | 1                         | The encryption flag. 0 if the data is not encrypted, 1 if the data is encrypted. |
| Creation timestamp                                 | uint64           | 8                         | Contains the UNIX timestamp of the start of the creation of this object.
| Passive objects                                    | uint64 Array     | number of files * 8       | Contains all objects which are affected by this virtual object.
| Root directory filenumbers                         | uint64 Array     | number of files * 8       | Contains an array/vector of virtual filenumbers, which lies in the root directory of this virtual logical container |
| BTreeMap: \<Filenumber, FileHeader segment number\> | \<uint64, uint64\> | \<Number of footers\> * 2*8 | Contains the segment number, where you will find the appropriate FileHeader. The map has to be stored sorted by keys (filenumbers).|
| BTreeMap: \<Filenumber, FileHeader offsets\>        | \<uint64, uint64\> | \<Number of offsets\> * 2*8 | Contains all offsets (of the appropriate segments) of the start values of the file headers . The map has to be stored sorted by keys (filenumbers). |
| BTreeMap: \<Filenumber, VirtualFileFooter segment number\> | \<uint64, uint64\> | \<Number of footers\> * 2*8 | Contains the segment number, where you will find the appropriate VirtualLogicalFileFooter. The map has to be stored sorted by keys (filenumbers). |
| BTreeMap: \<Filenumber, VirtualFileFooter offsets\>        | \<uint64, uint64\> | \<Number of offsets\> * 2*8 | Contains all offsets (of the appropriate segments) of the start values of the virtual logical file footers. The map has to be stored sorted by keys (filenumbers). |


### encrypted variant

| Name                                             | Type             | Length in bytes           | description |
|--------------------------------------------------|:----------------:|:-------------------------:|:------------|
| Magic bytes                                      | 0x7a666636       | 4                         | Start value to identify the footer. |
| footer length                                    | uint64           | 8                         | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version                                   | uint8            | 1                         | The footer version. |
| object number                                    | uint64           | 8                         | The appropriate object number |
| encryption flag                                  | uint8            | 1                         | The encryption flag. 0 if the data is not encrypted, 1 if the data is encrypted. |
| encrypted data blob                              | bytes            | variable                  | encrypted data blob, can be decrypted by the appropriate key (of the object header). |


## File footer

### Version 2

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| Magic bytes                 | 0x7A666649 | 4               | Start value to identify the footer.                                                                                            |
| footer length               | uint64     | 8               | The length of the footer in bytes, beginning with the number of magic bytes.                                                   |
| footer version              | uint8      | 1               | The footer version.                                                                                                            |
| file number                 | uint64     | 8               | THe appropriate file number.
| Acquisition start timestamp | uint64     | 8               | Contains the UNIX timestamp of the start of the acquisition. 																  |
| Acquisition end timestamp   | uint64     | 8               | Contains the UNIX timestamp of the end of the acquisition. 																	  |
| Hash header v2              | object     | variable        | This header contains the used hash values and algorithm types (hash header version 2 used here).								  |
| First chunk number          | uint64     | 8               | The first chunk number, used for this object. 																				  |
| Number of chunks            | uint64     | 8               | Number of chunks for this file object.                                                                                         |
| Length of data              | uint64     | 8               | The length of the file (uncompressed, unencrypted) in bytes. If the File has type "directory" or "symlink", the size is 0. 	  |

### encrypted variant

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| Magic bytes                 | 0x7A666649 | 4               | Start value to identify the footer.                                                                                            |
| footer length               | uint64     | 8               | The length of the footer in bytes, beginning with the number of magic bytes.                                                   |
| footer version              | uint8      | 1               | The footer version.                                                                                                            |
| file number                 | uint64     | 8               | The appropriate file number.
| encrypted data blob         | bytes      | variable        | encrypted data blob, can be decrypted by the appropriate key (of the object header).                                           |

## Virtual File footer

### Version 1

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| Magic bytes                 | 0x7a666637 | 4               | Start value to identify the footer.                                                                                            |
| footer length               | uint64     | 8               | The length of the footer in bytes, beginning with the number of magic bytes.                                                   |
| footer version              | uint8      | 1               | The footer version.                                                                                                            |
| file number                 | uint64     | 8               | THe appropriate file number.
| Hash header v2              | object     | variable        | This header contains the used hash values and algorithm types (hash header version 2 used here).								  |
| Length of data              | uint64     | 8               | The length of this (virtual) file. |
| virtual file footer content flag | uint8 | 1               | See [Virtual File Footer Content Flag](#virtual-file-footer-content-flag) for details. |
| content                     | depends on flag value | variable |

#### encrypted variant

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| Magic bytes                 | 0x7a666637 | 4               | Start value to identify the footer.                                                                                            |
| footer length               | uint64     | 8               | The length of the footer in bytes, beginning with the number of magic bytes.                                                   |
| footer version              | uint8      | 1               | The footer version.                                                                                                            |
| file number                 | uint64     | 8               | The appropriate file number.
| encrypted data blob         | bytes      | variable        | encrypted data blob, can be decrypted by the appropriate key (of the object header).                                           |

#### Virtual File Footer Content Flag

| flag value | description                 |
| ---------- |:---------------------------:|
| 00000000   | Contains VFM               |
| 00000001   | Contains directory filenumbers (inline) |
| 00000002   | Contains a path to linked file of a symlink (inline) |
| 00000003   | Contains hardlink filenumber (inline) |
| 00000004   | Contains rdev-id and special filetype flag (inline) |

##### VFM (Virtual File Map) Information (0x00000000)

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| VFM segment no.            | uint64     | 8               | The segment number of the appropriate VLFM. |
| VFM offset                 | uint64     | 8               | The offset (in the segment) of the appropriate VLFM. |

##### Directory filenumber (0x00000001)

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| filenumbers                 | Array/Vector of uint64       | Variable                | An array which contains the appropriate filenumbers of all children of this directory. |

##### Symlink (0x00000002)

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| Path to linked file | PlatformString                  | Variable                | The path to the file where this symlink links to. | 

##### hardlink (0x00000003)

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| file number         | uint64                  | 8                       | contains the file number to the file of the twin object   | 

##### Special file (0x00000004)

| Name                        | Type       | Length in bytes | description                                                                                                                    |
| --------------------------- |:----------:|:---------------:|:------------------------------------------------------------------------------------------------------------------------------ |
| rdev-id               | uint64                  | 8                       | The device ID of the originally (special) file.           |
| special filetype flag | uint8                   | 1                       | 0 if fifo-, 1 if char-, 2 if it's a block-device and 3 if it is a socket. | 