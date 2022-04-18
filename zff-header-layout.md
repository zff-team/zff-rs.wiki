# Header layouts

This area contains the appropriate structure of the headers.

## magic bytes

Each header (even if each is embedded in another) starts with a sequence of magic bytes. The following table shows you which header starts with which magic bytes:

| Magic bytes | header type |
|:-----------:|:-----------:|
| 0x7A66666D  | [Main header](#Main-header) |
| 0x7a666645  | [Main header (encrypted variant)](#Encrypted-main-header) |
| 0x7A666665  | [Encryption header](#Encryption-header) |
| 0x7A666670  | [PBE header](#PBE-header) |
| 0x7A666663  | [Compression header](#Compression-header) |
| 0x7A666673  | [Segment header](#Segment-header) |
| 0x7A666664  | [Description header](#Description-header) |
| 0x7A666668  | [Hash header](#hash-header) |
| 0x7A666666  | [File header](#file-header) |
| 0x7A66664F  | [Object header](#object-header) |
| 0x7A666643  | [Chunk header](#chunk-header) |


Some header contains structure objects. Each structure starts with a sequence of magic bytes too:

| Magic bytes | structure type                                      |
|:-----------:|:---------------------------------------------------:|
| 0x6b646670  | [KDF structure PBKDF2/SHA256](#kdf-structure-pbkdf2--sha256) |
| 0x6b646670  | [KDF structure Scrypt](#kdf-structure-scrypt) |
| 0x7a666648  | [Hash value structure](#hash-value-structure) |


### header length

The header length is the length of the header in bytes, including the magic bytes, the header length itself, the header version and all other content. A good example for this is the compression header, which has a header length of exactly 15 bytes.

## Main header

### Version 1:

#### Unencrypted main header

| Name                      |      Type         | Length in bytes | optional | description |
|---------------------------|:-----------------:|:---------------:|:--------:|:------------|
| Magic bytes               | 0x7A66666D        | 4               |          | Start value to identify the header. |
| Header length		  	    | uint64            | 8               |          | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version            | uint8             | 1               |          | The header version. The special thing about this version is that as soon as the header version of another header is changed, this header version also changes. | 
| encryption flag           | uint8             | 1               |          | flag to identify, if an encryption header is present - see [encryption flag](#encryption-flag) for more information. |
| Encryption header         | object            | variable        | :ballot_box_with_check: | The encryption header (if present). This header is **optional**. For further information about this header, see [encryption header](#encryption-header-layout). |
| Compression header        | object            | 15	          |          | The compression header contains several information about the used compression algorithm. See [compression header](#compression-header-layout) for more details. |
| Description header v1     | object            | variable        |          | The description header contains optional information about the case and the acquistion (e.g. "case number, examiner name, acqusition dates", ...). Description header version 1 has to be used here. |
| Hash header v1            | object	        | variable        |          | The hash header contains the used hash values and algorithm types. Hash header version 1 has to be used here. |
| chunk size	            | uint8	            | 1               |          | The used chunk size for the data. This value is used as a bit shift. E.g. is the value 15, you can calculate 1<<15 or 2^15 = 32768 bytes. 15 is the default value and a good compromise between image size, the compression ratio resulting from the LZ parsing and the reading/writing performance. This is the size of the original, uncompressed and unencrypted data. Size of compressed/encrypted data may differ. |
| signature flag            | uint8             | 1               |          | If an Ed25519 signature for each chunk was calculated, this flag contains 1, otherwise it contains a 0. |
| Segment size		        | uint64            | 8               |          | The size of the segments. If this value is 0, the segment size is UINT64::MAX = 18446744073709551615 bytes. ;) |
| Number of segments        | uint64            | 8               |          | The number of segments in this zff image. |
| Unique segment identifier | int64             | 8               |          | The unique number which is a part of every segment header. **Attention**: This is not an unsigned int.|
| Length of data            | uint64            | 8               |          | The length of the image (uncompressed, unencrypted) in bytes.

![Main header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_main_header_layout.png)

#### Encrypted main header

| Name                     |      Type         | Length in bytes |
|--------------------------|:-----------------:|:---------------:|
| Magic bytes              | 0x7a666645        | 4               |
| Header length		       | uint64            | 8               |
| Header version           | uint8             | 1               |
| encryption flag          | uint8             | 1               |
| Encryption header        | object            | variable        |
| length of encrypted data | uint64            | 8               |
| Encrypted data           | bytes             | variable        |

#### encryption flag

The encryption flag shows you, if the data section is not encrypted, or the data part is encrypted, or if the data part **and** the appropriate header (in Zff version 1, most parts of the main header are encrypted: in zff version 2, parts of the object header and file header are be encrypted) is encrypted.

| Value | description |
|-------|:-----------:|
| 0     | no encryption |
| 1     | data encryption |
| 2     | data + header encryption |

### Version 2: 

| Name                      | Type       | Length in bytes | Optional                | Description   |
| ------------------------- |:----------:|:---------------:|:-----------------------:|:------------- |
| Magic bytes               | 0x7A66666D | 4               |                         | Start value to identify the header. |
| Header length             | uint64     | 8               |                         | The length of the header in bytes, beginning  with the number of magic bytes. |
| Header version            | uint8      | 1               |                         | The header version. The header version of the main header corresponds to the version of the Zff container. |
| Chunk size                | uint8      | 1               |                         | The target chunk size for the data. This value is used as a bit shift. E.g. is the value 15, you can calculate 1<<15 or 2^15 = 32768 bytes. 15 is the default value and a good compromise between image/file size, the compression ratio and the reading/writing performance. However, this value represents the size of the data that is read at once and stored in a chunk. Since the data in the chunk may still be compressed and encrypted, this value may differ from the "real" chunk size. See also [Chunking](https://github.com/ph0llux/zff/wiki/chunking) |
| Segment size              | uint64     | 8               |                         | The target size of the segments. If this value is 0, the segment size is UINT64::MAX = 18446744073709551615 bytes. ;) |
| Unique segment identifier | int64      | 8               |                         | The unique number which is a part of every segment header. **Attention**: This is not an unsigned int. |

![Main header version 2](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_main_header_layout.png)

## Encryption header

If the data or the data+the header are encrypted, this header is present (encryption flag != 0, see [Encryption flag](#encryption-flag) for further information).

a note about the versions:
The encryption header in version 1 and 2 are nearly identical - version 1 enthält den PBE header in version 1 und version 2 enthält den PBE header in version 2.


| Name                                  | Type       | Length in bytes | description |
|---------------------------------------|:----------:|:---------------:|:------------|
| Magic bytes                           | 0x7A666665 | 4               | Start value to identify the header. |
| Header length in bytes                | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                        | uint8      | 1               | The header version.
| PBE header                            | object     | variable        | The PBE header contains the needed information to decrypt the encryption key, used for data (and header) encryption. See [PBE header](#pbe-header-layout) for more details.
| Encryption algorithm                  | uint8      | 1               | The used encryption algorithm for the data encryption. [Encryption algorithms](#encryption-algorithms)-section will show you the available encryption algorithms.
| encrypted encryption key              | bytes      | variable        | The encryption key for the encrypted data, in encrypted form. This key itself is encrypted with a password based encryption (PBE). Appropriate information about the PBE can be found in the [PBE header](#pbe-header-layout). 
| encryption key nonce                  | bytes      | 12              | The nonce/iv for the header encryption.

![Encryption header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_encryption_header.png)

### encryption algorithms

Current available encryption algorithms for the data encryption.

| Algorithm      | type value |
|----------------|:----------:|
| AES128-GCM-SIV | 0          |
| AES256-GCM-SIV | 1          |

## PBE header

If the data or the data+header of the zff image are encrypted with a password, you will find all needed parameters (e.g. used password based key derivation function, ...) to decrypt the data/header encryption key by this header.
The PBE header in version 1 and 2 are the same in themselves: the only difference is that version 2 only supports the PBKDF2/SHA256 KDF flag in version 1.
The PBE header in version 2 supports both flags.

### version 1

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x7A666670 | 4               | Start value to identify the header. |
| Header length in bytes      | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | 1               | The header version. |
| KDF flag		      		  | uint8      | 1               | The flag value shows you the used [key derivation function](#kdf-flag).
| encryption scheme flag      | uint8	   | 1  	         | The flag value shows you the used [encryption scheme](#encryption-scheme-flag) for the password based encryption. |
| KDF parameters    	      | object	   | variable        | A structure used to store the corresponding information for the used KDF. The type of the structure depends on the used KDF. See [KDF parameters](#kdf-parameters) for more details.
| PBEncryption nonce/IV       | bytes      | 16              | The used nonce/IV for the PBE (e.g. if you use AES-128-CBC, this is the IV). |

#### KDF Flag
| Scheme         | type value |
|----------------|:----------:|
| PBKDF2/SHA256	 | 0          |

#### Encryption scheme Flag
| Scheme         | type value |
|----------------|:----------:|
| AES128CBC      | 0          |
| AES256CBC      | 1          |

#### KDF parameters

The parameters for the available [KDFs](#KDF-flag) are stored in corresponding substructures.:

##### KDF structure PBKDF2 / SHA256

This structure contains all appropriate information used for the PBE method PBKDF2-SHA256 for the PBE header version 1(!).

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x6b646670 | 4               | Start value to identify the structure. |
| structure length            | uint64     | 8               | The length of the structure in bytes, beginning with the number of magic bytes. |
| iterations                  | uint32     | 4               | the number of iterations used in the PBKDF2. |
| salt                        | bytes      | 32              | the salt, used for the PBKDF2. |

![PBE header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_pbe_header.png)

### version 2

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x7A666670 | 4               | Start value to identify the header. |
| Header length in bytes      | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | 1               | The header version. |
| KDF flag		      		  | uint8      | 1               | The flag value shows you the used [key derivation function](#kdf-flag).
| encryption scheme flag      | uint8	   | 1  	         | The flag value shows you the used [encryption scheme](#encryption-scheme-flag) for the password based encryption. |
| KDF parameters    	      | object	   | variable        | A structure used to store the corresponding information for the used KDF. The type of the structure depends on the used KDF. See [KDF parameters](#kdf-parameters) for more details.
| PBEncryption nonce/IV       | bytes      | 16              | The used nonce/IV for the PBE (e.g. if you use AES-128-CBC, this is the IV). |

#### KDF Flag
| Scheme         | type value |
|----------------|:----------:|
| PBKDF2/SHA256	 | 0          |
| Scrypt		 | 1          |

#### Encryption scheme Flag
| Scheme         | type value |
|----------------|:----------:|
| AES128CBC      | 0          |
| AES256CBC      | 1          |

#### KDF parameters

The parameters for the available [KDFs](#KDF-flag) are stored in corresponding substructures.:

##### KDF structure PBKDF2 / SHA256

This structure contains all appropriate information used for the PBE method PBKDF2-SHA256 for the PBE header version 2(!).

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x6b646670 | 4               | Start value to identify the structure. |
| structure length            | uint64     | 8               | The length of the structure in bytes, beginning with the number of magic bytes. |
| iterations                  | uint32     | 4               | the number of iterations used in the PBKDF2. |
| salt                        | bytes      | 32              | the salt, used for the PBKDF2. |

##### KDF structure scrypt

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x6b646673 | 4               | Start value to identify the structure. |
| structure length            | uint64     | 8               | The length of the structure in bytes, beginning with the number of magic bytes. |
| log_n						  | uint8      | 1               | The log2 of the scrypt parameter N. |
| r                           | uint32     | 4               | Memory factor. |
| p                           | uint32     | 4               | parallelism factor. |
| salt                        | bytes      | 32              | the salt, used for the Scrypt-AES algorithm. |

![PBE header version 2](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_pbe_header.png)

## Compression header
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

![Compression header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_compression_header.png)

## Segment header

The segment header describes the current segment.

### Version 1

| Name                   |      Type      | Length in bytes | description |
|------------------------|:--------------:|:---------------:|:------------|
| Magic bytes            | 0x7A666673     | 4               | Start value to identify the header. |
| Header length          | uint64         | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version         | uint8          | 1               | The header version.
| Unique identifier      | int64      	  | 8               | An unique **identifier of the image**. Segments of the same zff image have the same identifier. This is an int64 (not uint64) random generated value. |
| Segment number         | uint64         | 8               | The number of the current segment. The first segment starts with the number 1. |
| length of segment      | uint64         | 8               | The length of the segment in bytes (including the length of the segment header). |
| footer offset          | uint64         | 8               | The offset where the appropriate segment footer offset starts. |

![Segment header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_segment_header_layout.png)

### Version 2

| Name                   |      Type      | Length in bytes | description |
|------------------------|:--------------:|:---------------:|:------------|
| Magic bytes            | 0x7A666673     | 4               | Start value to identify the header. |
| Header length          | uint64         | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version         | uint8          | 1               | The header version.
| Unique identifier      | int64          | 8               | An unique **identifier of the image**. Segments of the same zff image have the same identifier. This is an int64 (not uint64) random generated value. |
| Segment number         | uint64         | 8               | The number of the current segment. The first segment starts with the number 1. |

![Segment header version 2](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_segment_header_layout.png)


## description header

The description header contains information which describes the image (e.g. "case name", "examiner name", or "acquisition dates").

### Version 1

Several fields are **not required** as you can see below. This header has also a special detail; The describing fields like "case number" have an unique identifier. See [how to handle fields with an identifier](#how-to-handle-fields-with-an-identifier) for more details.

| Name                   | Type       | Identifier | Required? | description |
|------------------------|:----------:|:----------:|:---------:|:------------|
| Magic bytes                 | 0x7A666664 | -          | :ballot_box_with_check: | Start value to identify the header. |
| Header length in bytes      | uint64     | -          | :ballot_box_with_check: | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | -          | :ballot_box_with_check: | The header version. |
| Case number                 | String     | "cn"       |                         | The case number. |
| Evidence number             | String     | "ev"       |                         | The evidence number. |
| Examiner name               | String     | "ex"       |                         | The examiner name. |
| Notes                       | String     | "no"       |                         | If you want to store some additional notes. |
| Acquisition start timestamp | uint64     | "as"       | :ballot_box_with_check: | Contains the UNIX timestamp of the start of the acquisition. |
| Acquisition end timestamp   | uint64     | "ae"       | :ballot_box_with_check: | Contains the UNIX timestamp of the end of the acquisition. |

![Description header version 1](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_description_header_layout.png)

### Version 2

| Name                   	  | Type       		 | description |
|-----------------------------|:----------------:|:----------:|
| Magic bytes                 | 0x7A666664 		 | Start value to identify the header. |
| Header length in bytes      | uint64     		 | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      		 | The header version. |
| HashMap<identifier, value>  | <String, String> | Contains descriptive information about the object. There are a few fields that are already predefined (such as "examiner name"). These defaults should not be deviated from to ensure a certain standard across multiple tools. However, any additional information can be added to the hashmap. If, for example, the key "info001" is entered with the value "This is an information text", this is allowed. For further information see [description header hashmap](#description-header-hashmap) |

#### description header hashmap (for description header version 2)

The following identifiers are the only given identifiers.
The presence of these identifiers/values is optional - however, if e.g. an "examiner name" is specified, the identifier "ex" must be used - this is to ensure a certain standard across individual tools.
But you are not obliged to specify an "examiner name". Then the hashmap is correspondingly more empty.

| Identifier | value description      |
|------------|:-----------------------|
|   "cn"     | The case number.       |
|   "ev"     | The evidence number/id.|
|   "ex"     | The examiner name.     |
|   "no"     | If you want to store some additional notes. |

![Description header version 2](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_description_header_layout.png)

## hash header

This header contains the hash value(s) and appropriate hash type(s) of the data of the file.
Version 1 and version 2 are the same: only the version number is different because they contain subobjects in different version numbers.

| Name                            | Type            | Length in bytes | description                                                                  |
| ------------------------------- |:---------------:|:---------------:|:---------------------------------------------------------------------------- |
| Magic bytes                     | 0x7A666668      | 4               | Start value to identify the header.                                          |
| Header length                   | uint64          | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                  | uint8           | 1               | The header version.                                                          |
| Hash values                     | Structure Array | variable        | Contains an array of [hash value structure](#hash-value-structure)s.         |

### hash value structure

#### Version 1

| Name                        | Type         | Length in bytes | optional | description |
|-----------------------------|:------------:|:---------------:|:--------:|:------------|
| Magic bytes                 | 0x7a666648   | 4               |          | Start value to identify the structure. |
| structure length            | uint64       | 8               |          |  The length of the structure in bytes, beginning with the number of magic bytes. |
| structure version	          | uint8        | 1               |          | The header version. |
| hash type flag              | uint8        | 1               |          | The hash type flag. For more information about available hash types in zff, see [hash type-flag](#hash-type-flag). |
| Hash 		                  | Bytes        | variable        |          | The hash value itself. |

#### Version 2

| Name              | Type       | Length in bytes | optional                | description       |
| ----------------- |:----------:|:---------------:|:-----------------------:|:----------------- |
| Magic bytes       | 0x7a666648 | 4               |                         | Start value to identify the structure.    |
| structure length  | uint64     | 8               |                         | The length of the structure in bytes, beginning with the number of magic bytes.    |
| structure version | uint8      | 1               |                         | The header version. |
| hash type flag    | uint8      | 1               |                         | The hash type flag. For more information about available hash types in zff, see [hash type-flag](#hash-type-flag). |
| Hash              | Bytes      | variable        |                         | The hash value itself.  |
| ed25519 signature | bytes      | 64              | :ballot_box_with_check: | Only the corresponding hash value is signed with the private key. This allows the authenticity of the data to be guaranteed (provided the underlying cryptographic hash function is not broken), but in the event of manipulation it is not possible to determine which data has been manipulated. For this purpose, the per chunk signature must be activated.|


#### Hash types flag

| Algorithm             | type value |
|-----------------------|:----------:|
| Blake2b-512 (default) | 0          |
| SHA256 	            | 1          |
| SHA512                | 2          |
| SHA3-256              | 3          |

![Hash header](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_hash_header_layout.png)

## signature flag

The signature flag shows you, if there is no signature present, or just the hash values are signed or each chunk was signed separatly.

| Value | description |
|-------|:-----------:|
| 0     | no signature |
| 1     | hash value signatures only |
| 2     | per chunk and hash value signatures |

## file header

### unencrypted variant:

| Name               						| Type       	   | Length in bytes 		  | description                                                                                                                |
| ------------------------------------------|:----------------:|:-------------------------:|:-------------------------------------------------------------------------------------------------------------------------- |
| Magic bytes        						| 0x7A666666  	   | 4               		  | Start value to identify the header.                                                                                        |
| Header length      						| uint64     	   | 8               		  | The length of the header in bytes, beginning with the number of magic bytes.                                               |
| Header version     						| uint8      	   | 1               		  | The header version.                                                                                                        |
| File number        						| uint64     	   | 8               		  | The current file number of this Container. The first file number is 1.                                                     |
| File type          						| uint8      	   | 1               		  | The Filetype: see [FileType flags](#file-type-flags) for further information.                                              |
| File name          						| String     	   | variable        		  | The name of this File/Directory/Symlink.                                                                                   |
| parent file number 						| uint64	       | 8 			    		  | The file number of the parent directory. If no parent directory exists for this file, this field contains a 0.			 |
| atime				 						| uint64     	   | 8               		  | Corresponds to the **atime** field of stat on Unix platforms and the **ftLastAccessTime** field on Windows platforms.		 |
| mtime              						| uint64     	   | 8               		  | Corresponds to the **mtime** field of stat on Unix platforms and the **ftLastWriteTime** field on Windows platforms.		 |
| ctime              						| uint64     	   | 8               		  | Corresponds to the **ctime** field of stat on Unix platforms and the **ftLastWriteTime** field on Windows platforms.       |
| btime              						| uint64     	   | 8               		  | Corresponds to the **btime** field of statx on Linux kernel starting from to 4.11, the birthtime field of stat on other Unix platforms, and the **ftCreationTime** field on Windows platforms. |
| HashMap: <metadata extension keys, value> | <String, String> | (<Length of key> + <Length of value>) * <Number of entries> | Contains the extended metadata information (Like the UID or GID of the file on unix systems, see [file metadata extensions](#file-metadata-extended-information)). |

### encrypted variant

| Name               | Type       | Length in bytes |
| ------------------ |:----------:|:---------------:|
| Magic bytes        | 0x7A666666 | 4               |
| Header length      | uint64     | 8               |
| Header version     | uint8      | 1               |
| File number        | uint64     | 8               |
| Encrypted data     | bytes      | variable        |

### file metadata extended information

Keys and values are strings.

The table shown below is not exhaustive and can be extended as desired. In particular, Apple's MDItems cannot all be listed in this wiki.
In principle, any key-value pairs can be stored here.
Only a few are predefined (e.g. UID or GID) to ensure a certain compatibility between individual implementations.

| Key              | Description                                             | Available on |
| ---------------- |:--------------------------------------------------------|:------------:|
| devid            | The ID of the device which has contained the file.\*    | Unix         |
| inode            | The inode number of the file.                           | unix         |
| mode             | The permissions of the file. Will be stored as decimal value, following the [layout of POSIX types and modes](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/sys_stat.h.html). | unix         |
| uid              | The user id of the file.                                | unix         |
| gid              | The group id of the file.                               | unix         |
| dwFileAttributes | The value of the dwFileAttributes field.                | windows      |
| <Apple MdItem>   | Could represent any MdItem entry of a file on an Apple file system. However, there are too many to list them all here now. Have a look at the [Apple documentation](https://developer.apple.com/documentation/coreservices/file_metadata/mditem). | MacOS |


### file type flags

| flag value | description |
| ---------- |:-----------:|
| 1          | file        |
| 2          | directory   |
| 3          | symlink     |
| 4          | hardlink    |

![File header](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_file_header_layout.png)

## object header

### unencrypted variant

| Name                  | Type       | Length in bytes | Optional     | description     |
| --------------------- |:----------:|:---------------:|:------------ |:----------------|
| Magic bytes           | 0x7A66664F | 4               |              | Start value to identify the header.  |
| Header length         | uint64     | 8               |              | The length of the header in bytes, beginning with the number of magic bytes.   |
| Header version        | uint8      | 1               |              | The header version.       |
| Object number         | uint64     | 8               |              | The number of this object, first object starts with 1.                        |
| encryption flag       | uint8      | 1               |              | flag to identify, if an encryption header is present - see [encryption flag](#encryption-flag) for more information. |
| Encryption header     | object     | variable        | :ballot_box_with_check: |The encryption header (if present). This header is **optional**. For further information about this header, see [encryption header](#encryption-header-layout). |
| Compression header    | object     | 15              |              | The compression header contains several information about the used compression algorithm for this object. See [compression header](#compression-header-layout) for more details. |
| Signature flag        | uint8      | 1               |              | See [signature flag](#signature-flag) for appropriate values. |
| Description header v2 | object     | variable        |              | The description header contains optional information about the case and the acquistion (e.g. "case number, examiner name, acqusition dates", ...). See [description header](#description-header-layout) for details. Description header version 2 has to be used here. |
| Object type           | uint8      | 1               |              | The type of this object. See [Object type](#object-type) for further information.   |

### encrypted variant

| Name               | Type       | Length in bytes |
| ------------------ |:----------:|:---------------:|
| Magic bytes        | 0x7A66664F | 4               |
| Header length      | uint64     | 8               |
| Header version     | uint8      | 1               |
| Object number      | uint64     | 8               |
| encryption flag    | uint8      | 1               |
| Encryption header  | object     | variable        | 
| Encrypted data     | bytes      | variable        |

### object type

| flag value | description       |
| ---------- |:-----------------:|
| 0          | physical dump     |
| 1          | logical container |

![Object header](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v2_object_header.png)

## chunk header

| Name              | Type       | Length in bytes | optional                | description    |
| ----------------- |:----------:|:---------------:|:-----------------------:|:------ |
| Magic bytes       | 0x7A666643 | 4               |                         | Start value to identify the header.  |
| Header length     | uint64     | 8               |                         | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version    | uint8      | 1               |                         | The header version. |
| chunk number      | uint64     | 8               |                         | The number of the current chunk. The first chunk number is 1.   |
| chunk size        | uint64     | 8               |                         | The size of this chunk. |
| CRC32             | uint32     | 4               |                         | A CRC32 to check the integrity of this chunk. Note: To check the authenticity or the integrity of the image, you should use the ed25519 signature or the hash value(s). This CRC32 is only to identify copy errors or similar issues.  |
| flags             | uint8      | 1               |                         | See [ChunkHeader flags](#chunk-header-flags) for further information.  |
| ed25519 signature | bytes      | 64              | :ballot_box_with_check: | This field is **optional**. A hash value is not sufficient to guarantee the authenticity of the data (after all, it can simply be recalculated after the data has been manipulated). The Ed25519 signature is used for this purpose. This is calculated per chunk using the private/public key method and stored in the header. If the data is manipulated, it can be determined exactly in which chunk this took place. |

### chunk header flags

| flag       | value                                                                                                                   |
| ---------- |:-----------------------------------------------------------------------------------------------------------------------:|
| 0x00000001 | The flag is set to 1 if the contents of this chunk were zeroed due to read errors of the input medium (I/O read error). |
| 0x00000010 | The flag is set to 1 if the data in this chunk was compressed.                                                          |

![Chunk header](https://github.com/ph0llux/zff/blob/gh-pages/assets/header_layout/zff_v1_chunk_header_layout.png)

[![CC BY SA 4.0](https://licensebuttons.net/l/by-sa/4.0/88x31.png)](https://creativecommons.org/licenses/by-sa/4.0/)