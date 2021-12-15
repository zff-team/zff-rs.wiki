# Zff general layout
Zff in general contains a header (called "main header") followed by the chunked data (e.g. from entire disk image, physical memory, ...):
![Zff general layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/zff_general_layout.png?raw=true)

But if the Zff image was splitted into multiple segment files, only the first segment file contains a layout with a main header, followed by the segment header as shown before. The other segment files start with a segment header, followed by the chunked data. Here is an example representation of a dump, segmented into 3 files: 
![Zff general layout splitted](https://github.com/ph0llux/zff/blob/gh-pages/assets/zff_general_layout_splitted.png?raw=true)

# Header layouts
The [main header](#main-header-layout) contains several other headers (e.g. a compression header, a description header, ...). Each header starts with some magic bytes, followed by the header length and the header version.

### magic bytes
Each header (even if each is embedded in another) starts with a sequence of magic bytes. The following table shows you which headers start with which magic bytes:

| Magic bytes | header type |
|:-----------:|:-----------:|
| 0x7A66666D  | [(unencrypted) main header](#unencrypted-main-header) |
| 0x7a666645  | [(encrypted) main header](#encrypted-main-header)     |
| 0x7A666665  | [encryption header](#encryption-header-layout)        |
| 0x7A666670  | [PBE header](#pbe-header-layout)                      |
| 0x7A666663  | [compression header](#compression-header-layout)      |
| 0x7A666664  | [description header](#description-header-layout)      |
| 0x7A666668  | [hash header](#hash-header-layout)                    |
| 0x7A666673  | [segment header](#segment-header-layout)              |
| 0x7A666643  | [chunk header](#chunk-header-layout)                  |

Some header contains structure objects. Each structure starts with a sequence of magic bytes too:

| Magic bytes | structure type |
|:-----------:|:--------------------:|
| 0x6b646670  | [KDF->PBKDF2/SHA256](#kdf-structure-pbkdf2--sha256) |
| 0x7a666648  | [Hash value structure](#hash-value-structure) |

Segments are a special case: a segment has already a header and a footer. This segment footer starts with some magic bytes too:

| Magic bytes | footer type |
|:-----------:|:-----------:|
| 0x7A666646  | [Segment footer](#segment-footer-layout) |

### header length
The header length is the length of the header in bytes, including the magic bytes, the header length itself, the header version and all other content. A good example for this is the compression header, which has a header length of exactly 15 bytes.

## Main header layout

### unencrypted main header

The main header can be optional encrypted with a password (using password based encryption following the PKCS#5).
The layout of the **unencrypted** main header is:
| Name                    |      Type         | Length in bytes | optional | description |
|-------------------------|:-----------------:|:---------------:|:--------:|:------------|
| Magic bytes             | 0x7A66666D        | 4               |          | Start value to identify the header. |
| Header length		  | uint64            | 8               |          | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version          | uint8             | 1               |          | The header version. The special thing about this version is that as soon as the header version of another header is changed, this header version also changes. | 
| encryption flag         | uint8             | 1               |          | flag to identify, if an encryption header is present - see [encryption flag](#encryption-flag) for more information. |
| Encryption header       | object            | variable        | :ballot_box_with_check: | The encryption header (if present). This header is **optional**. For further information about this header, see [encryption header](#encryption-header-layout). |
| Compression header      | object            | 15	        |          | The compression header contains several information about the used compression algorithm. See [compression header](#compression-header-layout) for more details. |
| Description header      | object            | variable        |          | The description header contains optional information about the case and the acquistion (e.g. "case number, examiner name, acqusition dates", ...). See [description header](#description-header-layout) for details. |
| Hash header             | object	      | variable        |          | The hash header contains the used hash values and algorithm types. See [hash header](#hash-header-layout) for further information. |
| chunk size	          | uint8	      | 1               |          | The used chunk size for the data. This value is used as a bit shift. E.g. is the value 15, you can calculate 1<<15 or 2^15 = 32768 bytes. 15 is the default value and a good compromise between image size, the compression ratio resulting from the LZ parsing and the reading/writing performance. This is the size of the original, uncompressed and unencrypted data. Size of compressed/encrypted data may differ. |
| signature flag          | uint8             | 1               |          | If an Ed25519 signature for each chunk was calculated, this flag contains 1, otherwise it contains a 0. |
| Segment size		  | uint64            | 8               |          | The size of the segments. If this value is 0, the segment size is UINT64::MAX = 18446744073709551615 bytes. ;) |
| Number of segments      | uint64            | 8               |          | The number of segments in this zff image. |
| Unique segment identifier | int64           | 8               |          | The unique number which is a part of every segment header.
| Length of data          | uint64            | 8               |          | The length of the image (uncompressed, unencrypted) in bytes.

### encrypted main header

If you've chosen the option to encrypt the header, the **encrypted** main header has the following layout:

| Name                     |      Type         | Length in bytes |
|--------------------------|:-----------------:|:---------------:|
| Magic bytes              | 0x7a666645        | 4               |
| Header length		   | uint64            | 8               |
| Header version           | uint8             | 1               |
| encryption flag          | uint8             | 1               |
| Encryption header        | object            | variable        |
| length of encrypted data | uint64            | 8               |
| Encrypted data           | bytes             | variable        |

### encryption flag
The encryption flag shows you, if the image is not encrypted, or the data part of the image is encrypted, or if the data part and the main header is encrypted.
| Value | description |
|-------|:-----------:|
| 0     | no encryption |
| 1     | data encryption |
| 2     | data + header encryption |

## encryption header layout
The encryption header is an optional part of the main header. If the data or the data+the header are encrypted, this header is present.
| Name                                  | Type       | Length in bytes | description |
|---------------------------------------|:----------:|:---------------:|:------------|
| Magic bytes                           | 0x7A666665 | 4               | Start value to identify the header. |
| Header length in bytes                | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                        | uint8      | 1               | The header version.
| PBE header                            | object     | variable        | The PBE header contains the needed information to decrypt the encryption key, used for data (and header) encryption. See [PBE header](#pbe-header-layout) for more details.
| Encryption algorithm                  | uint8      | 1               | The used encryption algorithm for the data encryption. [Encryption algorithms](#encryption-algorithms)-section will show you the available encryption algorithms.
| length of encr. encryption key        | uint64     | 8               | Number of bytes you should read next and interpret as the encrypted encryption key. |
| encrypted encryption key              | bytes      | variable        | The encryption key for the encrypted data, in encrypted form. This key itself is encrypted with a password based encryption (PBE). Appropriate information about the PBE can be found in the [PBE header](#pbe-header-layout). 
| length of encryption key nonce        | uint64     | 8               | Number of bytes you should read next and interpret as the encrypted encryption key. |
| encryption key nonce                  | bytes      | 12              | The nonce/iv for the header encryption.

### encryption algorithms
Current available encryption algorithms for the data encryption.
| Algorithm      | type value |
|----------------|:----------:|
| AES128-GCM-SIV | 0          |
| AES256-GCM-SIV | 1          |

## PBE header layout
If the data or the data+header of the zff image are encrypted with a password, you will find all needed parameters (e.g. used password based key derivation function, ...) to decrypt the data/header encryption key in this header.
| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x7A666670 | 4               | Start value to identify the header. |
| Header length in bytes      | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | 1               | The header version. |
| KDF flag		      | uint8      | 1               | The flag value shows you the used [key derivation function](#kdf-flag).
| encryption scheme flag      | uint8	   | 1  	     | The flag value shows you the used [encryption scheme](#encryption-scheme-flag) for the password based encryption. |
| KDF parameters    	      | object	   | variable        | A structure used to store the corresponding information for the used KDF. The type of the structure depends on the used KDF. See [KDF parameters](#kdf-parameters) for more details.
| length of the nonce/IV      | uint64     | 8               | Number of bytes you should read next and interpret as the PBEncryption nonce/IV. |
| PBEncryption nonce/IV       | bytes      | 16              | The used nonce/IV for the PBE (e.g. if you use AES-128-CBC, this is the IV). |

### KDF Flag
| Scheme         | type value |
|----------------|:----------:|
| PBKDF2/SHA256	 | 0          |
### Encryption scheme Flag
| Scheme         | type value |
|----------------|:----------:|
| AES128CBC      | 0          |
| AES256CBC      | 1          |
### KDF parameters
The parameters for the available [KDFs](#KDF-flag) are stored in corresponding substructures.:
###### KDF structure PBKDF2 / SHA256
This structure contains all appropriate information used for the PBE method PBKDF2-SHA256.
| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x6b646670 | 4               | Start value to identify the structure. |
| structure length            | uint64     | 8               | The length of the structure in bytes, beginning with the number of magic bytes. |
| iterations                  | uint16     | 2               | the number of iterations used in the PBKDF2. |
| salt                        | bytes      | 32              | the salt, used for the PBKDF2. |

## compression header layout
The compression header contains all information used for the data compression. header parts never be compressed.
| Name                    | Type       | Length in bytes | description |
|------------------------------|:----------:|:---------------:|:------------|
| Magic bytes                  | 0x7A666663 | 4               | Start value to identify the header. |
| Header length in bytes       | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version               | uint8      | 1               | The header version. |
| compression algorithm flag   | uint8      | 1               | The used compression algorithm flag value. The [compression algorithm flag](#compression-algorithm-flag) section shows you the appropriate algorithm of the flag value. |
| compression level            | uint8      | 1               | The used compression level |
| compression threshold        | float32    | 4               | This is the required threshold for the compressed data. If this threshold is not reached, the corresponding chunk is not compressed. As an example: If the threshold value is 1.5, there must also be at least a compression ratio (uncompressed size / compressed size = compression ratio) of 1.5 for the data to be stored in compressed form. The default value for this is 1.05. |

### compression algorithm flag
The available compression algorithms with the corresponding flag values.
| Algorithm | type value |
|-----------|:----------:|
| None      | 0          |
| ZSTD      | 1          |
| LZ4       | 2          |

## description header layout
The description header contains information which describes the image (e.g. "case name", "examiner name", or "acquisition dates"). Several fields are **not required** as you can see below. This header has also a special detail; The describing fields like "case number" have an unique identifier. See [how to handle fields with an identifier](#how-to-handle-fields-with-an-identifier) for more details.
| Name                   | Type       | Identifier | Required? | description |
|------------------------|:----------:|:----------:|:---------:|:------------|
| Magic bytes                 | 0x7A666664 | -          | :ballot_box_with_check: | Start value to identify the header. |
| Header length in bytes      | uint64     | -          | :ballot_box_with_check: | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | -          | :ballot_box_with_check: | The header version. |
| Case number                 | String     | "cn"       |           | The case number. |
| Evidence number             | String     | "ev"       |           | The evidence number. |
| Examiner name               | String     | "ex"       |           | The examiner name. |
| Notes                       | String     | "no"       |           | If you want to store some additional notes. |
| Acquisition start timestamp | uint64     | "as"       | :ballot_box_with_check: | Contains the UNIX timestamp of the start of the acquisition. |
| Acquisition end timestamp   | uint64     | "ae"       | :ballot_box_with_check: | Contains the UNIX timestamp of the end of the acquisition. |

### how to handle fields with an identifier
A field with an identifier is special. The following is an example of a string with identifier:
| Name                  | type   | length in bytes     | description |
|-----------------------|:------:|:-------------------:|:------------|
| identifier length     | uint8  | 1                   | The length of the identifier, in the following field. |
| identifier            | String | =identifier length  | The identifier itself. |
| length of the String  | uint64 | 8                   | The length of the string, in the following field. |
| Value (String) itself | String | variable            | The String value itself. |

## hash header layout
This header contains the hash value(s) and appropriate hash type(s) of the data of the image.

| Name                            | Type            | Length in bytes | description |
|---------------------------------|:---------------:|:---------------:|:------------|
| Magic bytes                     | 0x7A666668      | 4               | Start value to identify the header. |
| Header length                   | uint64          | 8   	       | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                  | uint8           | 1               | The header version. |
| Number of Hash value structures | uint64          | 8               | The number of containing hash value structures. |
| Hash values                     | Structure Array | variable        | Contains an array of [hash value structure](#hash-value-structure)s. 

### hash value structure
| Name                        | Type         | Length in bytes | optional | description |
|-----------------------------|:------------:|:---------------:|:--------:|:------------|
| Magic bytes                 | 0x7a666648   | 4               |          | Start value to identify the structure. |
| structure length            | uint64       | 8               |          |  The length of the structure in bytes, beginning with the number of magic bytes. |
| structure version	      | uint8        | 1               |          | The header version. |
| hash type flag              | uint8        | 1               |          | The hash type flag. For more information about available hash types in zff, see [hash type-flag](#hash-type-flag). |
| length of hash              | uint64       | 8     | The length of the hash value in the following field. |
| Hash 		              | Bytes        | variable        |:ballot_box_with_check: | The hash value itself. |

#### Hash types flag
| Algorithm             | type value |
|-----------------------|:----------:|
| Blake2b-512 (default) | 0          |
| SHA256 	        | 1          |
| SHA512                | 2          |
| SHA3-256              | 3          |

## Segment header layout
The segment header describes the current segment.
| Name                   |      Type      | Length in bytes | description |
|------------------------|:--------------:|:---------------:|:------------|
| Magic bytes            | 0x7A666673     | 4               | Start value to identify the header. |
| Header length          | uint64         | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version         | uint8          | 1               | The header version.
| Unique identifier      | int64      	  | 8               | An unique **identifier of the image**. Segments of the same zff image have the same identifier. This is an int64 (not uint64) random generated value. |
| Segment number         | uint64         | 8               | The number of the current segment. The first segment starts with the number 1. |
| length of segment      | uint64         | 8               | The length of the segment in bytes (including the length of the segment header). |
| footer offset          | uint64         | 8               | The offset where the appropriate segment footer offset starts. |

## Segment footer layout
The segment footer contains all offsets (or startpoints) for the appropriate chunks.
| Name              | Type         | Length in bytes         | description |
|-------------------|:------------:|:-----------------------:|:------------|
| Magic bytes       | 0x7A666646   | 4                       | Start value to identify the footer. |
| footer length     | uint64       | 8                       | The length of the footer in bytes, beginning with the number of magic bytes. |
| footer version    | uint8        | 1                       | The footer version. |
| Number of offsets | uint64       | 8                       | The count of offsets |
| Offsets           | uint64 array | <Number of offsets> * 8 | The offsets to the chunks. Default is array-index+1 == chunk number. |

## chunk header
| Name                   |      Type         | Length in bytes | optional | description |
|-------------------|:-----------------:|:---------------:|:--------:|:------------|
| Magic bytes       | 0x7A666643        | 4    |          | Start value to identify the header. |
| Header length     | uint64            | 8    |          | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version    | uint8             | 1    |		  | The header version. |
| chunk number	    | uint64	        | 8    |		  | The number of the current chunk. The first chunk number is 1. |
| chunk size        | uint64            | 8    |		  | The size of this chunk. |
| CRC32		    | uint32		| 4    |		  | A CRC32 to check the integrity of this chunk. Note: To check the authenticity or the integrity of the image, you should use the ed25519 signature or the hash value(s). This CRC32 is only to identify copy errors or similar issues. |
| flags             | uint8             | 1    |                  | See [ChunkHeader flags](#chunk-header-flags) for further information. |
| ed25519 signature | bytes	        | 64   |:ballot_box_with_check: | This field is **optional**. A hash value is not sufficient to guarantee the authenticity of the data (after all, it can simply be recalculated after the data has been manipulated). The Ed25519 signature is used for this purpose. This is calculated per chunk using the private/public key method and stored in the header. If the data is manipulated, it can be determined exactly in which chunk this took place. |

##### chunk header flags
| flag       | value |
|------------|:-----:|
| 0x00000001 | The flag is set to 1 if the contents of this chunk were zeroed due to read errors of the input medium (I/O read error). |
| 0x00000010 | The flag is set to 1 if the data in this chunk was compressed. |

# data section layout
The stored data is chunked into data chunks. Each chunk contains a chunk header followed by the corresponding data.
According to the segment size, the chunks are grouped one after the other.
A segment with a corresponding number of chunks always starts with a segment header. The only exception is the first segment - this has a main header, followed by the first segment header.

![Chunked data layout](https://github.com/ph0llux/zff/blob/gh-pages/assets/chunked_data_layout.png?raw=true)