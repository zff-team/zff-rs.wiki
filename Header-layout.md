This area contains the appropriate structure of the Zffv3 headers.

## Magic bytes

Each header (even if each is embedded in another) starts with a sequence of magic bytes.
The following table shows you which header starts with which magic bytes:

| Magic bytes | header type |
|:-----------:|:-----------:|
| 0x7A66666D  | [Main header](#main-header) |
| 0x7A66666D  | [Segment header](#segment-header) |
| 0x7A666665  | [Encryption header](#encryption-header) |
| 0x7A666670  | [PBE header](#pbe-header) |
| 0x7A666663  | [Compression header](#compression-header) |
| 0x7A666664  | [Description header](#description-header) |
| 0x7A666668  | [Hash header](#hash-header) |
| 0x7A666666  | [File header](#file-header) |
| 0x7A66664F  | [Object header](#object-header) |
| 0x7A666643  | [Chunk header](#chunk-header) |
| 0x7a666678  | [ChunkMap](#chunk-map) |


Some header contains structure objects. Each structure starts with a sequence of magic bytes too:

| Magic bytes | structure type                                      |
|:-----------:|:---------------------------------------------------:|
| 0x6b646670  | [KDF structure PBKDF2/SHA256](#kdf-structure-pbkdf2--sha256) |
| 0x6b646670  | [KDF structure Scrypt](#kdf-structure-scrypt) |
| 0x7a666648  | [Hash value structure](#hash-value-structure) |


### Header length

The header length is the length of the header in bytes, including the magic bytes, the header length itself,
the header version and all other content. A good example for this is the [compression header](#compression-header), which has a header length of exactly 15 bytes.

## Main header / Zff magic bytes

### Version 3: 

The Main header was removed in Zff version 3 and replaced through the [Segment header](#segment-header) (in version 3).
Note that the [Segment header](#segment-header) version 3 now is identified through the same magic bytes, which also identifies the old Main header (for Zff version 1 and version 2).

## Segment header

The segment header describes the current segment.

### Version 3

| Name                   |      Type      | Length in bytes | description |
|------------------------|:--------------:|:---------------:|:------------|
| Magic bytes            | 0x7A66666D     | 4               | Start value to identify the header. |
| Header length          | uint64         | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version         | uint8          | 1               | The header version.
| Unique identifier      | uint64         | 8               | An unique **identifier of the zff container**. Segments of the same zff container have the same identifier. |
| Segment number         | uint64         | 8               | The number of the current segment. The first segment starts always with the number 1. |
| ChunkMap size          | uint64         | 8               | Default target size for each ChunkMap (last chunk map may have a different size). Mandatory requirement: size % 16 = 0. |


## Encryption header

If the data or the data+the header are encrypted, this header is present (encryption flag != 0, see [Encryption flag](#encryption-flag) for further information).

## Version 2

| Name                                  | Type       | Length in bytes | description |
|---------------------------------------|:----------:|:---------------:|:------------|
| Magic bytes                           | 0x7A666665 | 4               | Start value to identify the header. |
| Header length in bytes                | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                        | uint8      | 1               | The header version.
| PBE header                            | object     | variable        | The PBE header contains the needed information to decrypt the encryption key, used for data (and header) encryption. See [PBE header](#pbe-header-layout) for more details.
| Encryption algorithm                  | uint8      | 1               | The used encryption algorithm for the data encryption. [Encryption algorithms](#encryption-algorithms)-section will show you the available encryption algorithms.
| encrypted encryption key              | bytes      | variable        | The encryption key for the encrypted data, in encrypted form. This key itself is encrypted with a password based encryption (PBE). Appropriate information about the PBE can be found in the [PBE header](#pbe-header-layout). 

### Encryption algorithms

Current available encryption algorithms for the data encryption.

| Algorithm        | type value |
|------------------|:----------:|
| AES128-GCM       | 0          |
| AES256-GCM       | 1          |
| Chacha20Poly1305 | 2          |

#### Encryption flag

The encryption flag shows you, if the data section is not encrypted,
or if the data part **and** the appropriate header/footer (in zff version 3, parts of the object header, 
file header, object footer and file footer are be encrypted) is encrypted.

| Value | description                   |
|-------|:-----------------------------:|
| 0     | no encryption                 |
| 1     | data + metadata encryption    |

## PBE header

If the data of the zff object is encrypted with a password, you will find all needed parameters (e.g. used password based key derivation function, ...) to decrypt the data/header encryption key by this header.  

### Version 2

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x7A666670 | 4               | Start value to identify the header. |
| Header length in bytes      | uint64     | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8      | 1               | The header version. |
| KDF flag                    | uint8      | 1               | The flag value shows you the used [key derivation function](#kdf-flag).
| encryption scheme flag      | uint8      | 1               | The flag value shows you the used [encryption scheme](#encryption-scheme-flag) for the password based encryption. |
| KDF parameters              | object     | variable        | A structure used to store the corresponding information for the used KDF. The type of the structure depends on the used KDF. See [KDF parameters](#kdf-parameters) for more details.
| PBEncryption nonce/IV       | bytes      | 16              | The used nonce/IV for the PBE (e.g. if you use AES-128-CBC, this is the IV). |

#### KDF Flag
| Scheme         | type value |
|----------------|:----------:|
| PBKDF2/SHA256  | 0          |
| Scrypt         | 1          |
| Argon2         | 2          |

#### Encryption scheme Flag
| Scheme         | type value |
|----------------|:----------:|
| AES128CBC      | 0          |
| AES256CBC      | 1          |

#### KDF parameters

The parameters for the available [KDFs](#KDF-flag) are stored in corresponding substructures.:

##### KDF structure PBKDF2 / SHA256

This structure contains all appropriate information used for the PBE method PBKDF2-SHA256 for the PBE header.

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
| log_n                       | uint8      | 1               | The log2 of the scrypt parameter N. |
| r                           | uint32     | 4               | Memory factor. |
| p                           | uint32     | 4               | parallelism factor. |
| salt                        | bytes      | 32              | the salt, used for the Scrypt-AES algorithm. |

##### KDF structure argon2id

| Name                        | Type       | Length in bytes | description |
|-----------------------------|:----------:|:---------------:|:------------|
| Magic bytes                 | 0x6b646661 | 4               | Start value to identify the structure. |
| structure length            | uint64     | 8               | The length of the structure in bytes, beginning with the number of magic bytes. |
| mem_cost                    | uint32     | 4               | The mem_cost parameter of argon2id. |
| lanes                       | uint32     | 4               | The lanes parameter. |
| salt                        | bytes      | 32              | the salt, used for the Scrypt-AES algorithm. |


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

## Description header

The description header contains information which describes the image (e.g. "case name", "examiner name", or "acquisition dates").

### Version 2

| Name                      | Type           | description |
|-----------------------------|:----------------:|:----------:|
| Magic bytes                 | 0x7A666664     | Start value to identify the header. |
| Header length in bytes      | uint64         | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version              | uint8          | The header version. |
| HashMap\<identifier, value\>  | \<String, String\> | Contains descriptive information about the object. There are a few fields that are already predefined (such as "examiner name"). These defaults should not be deviated from to ensure a certain standard across multiple tools. However, any additional information can be added to the hashmap. If, for example, the key "info001" is entered with the value "This is an information text", this is allowed. For further information see [description header hashmap](#description-header-hashmap) |

#### Description header hashmap

The following identifiers are the only given identifiers.
The presence of these identifiers/values is optional - however, if e.g. an "examiner name" is specified, the identifier "ex" must be used - this is to ensure a certain standard across individual tools.
But you are not obliged to specify an "examiner name". Then the hashmap is correspondingly more empty.

| Identifier | value description      |
|------------|:-----------------------|
|   "cn"     | The case number.       |
|   "ev"     | The evidence number/id.|
|   "ex"     | The examiner name.     |
|   "no"     | If you want to store some additional notes. |
|   "tn"     | The name of the appropriate extraction tool. E.g. "zffacquire" |
|   "tv"     | The version of the appropriate extraction tool. E.g. "1.0.1-beta.1" |

## Hash header

This header contains the hash value(s) and appropriate hash type(s) of the data of the file.

### Version 2

| Name                            | Type            | Length in bytes | description                                                                  |
| ------------------------------- |:---------------:|:---------------:|:---------------------------------------------------------------------------- |
| Magic bytes                     | 0x7A666668      | 4               | Start value to identify the header.                                          |
| Header length                   | uint64          | 8               | The length of the header in bytes, beginning with the number of magic bytes. |
| Header version                  | uint8           | 1               | The header version.                                                          |
| Hash values                     | Structure Array | variable        | Contains an array of [hash value structure](#hash-value-structure)s.         |

### hash value structure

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
| Blake2b-512 		    | 0          |
| SHA256                | 1          |
| SHA512                | 2          |
| SHA3-256              | 3          |
| Blake3 (default)		| 4 		 |

## Signature flag

The signature flag shows you, if there is no signature present, or just the hash values are signed or each chunk was signed separatly.

| Value | description |
|-------|:-----------:|
| 0     | no signature |
| 1     | hash value signatures only |

## File header

### Version 2

#### Unencrypted variant:

| Name                          | Type           | Length in bytes      | description                                                                                                                |
| ------------------------------|:--------------:|:--------------------:|:-------------------------------------------------------------------------------------------------------------------------- |
| Magic bytes                   | 0x7A666666     | 4                    | Start value to identify the header.                                                                                        |
| Header length                 | uint64         | 8                    | The length of the header in bytes, beginning with the number of magic bytes.                                               |
| Header version                | uint8          | 1                    | The header version.                                                                                                        |
| File number                   | uint64         | 8                    | The current file number of this Container. The first file number is 1.                                                     |
| File type                     | uint8          | 1                    | The Filetype: see [FileType flags](#file-type-flags) for further information.                                              |
| File name                     | PlatformString | variable             | The name of this File/Directory/Symlink.                                                                                   |
| parent file number            | uint64         | 8                    | The file number of the parent directory. If no parent directory exists for this file, this field contains a 0.       |
| HashMap: \<metadata extension keys, value\> | \<String, ExtendedValue\> | (\< Length of key \> + \< Length of value \>) * \< Number of entries \> | Contains the extended metadata information (Like the UID or GID of the file on unix systems, see [file metadata extensions](#file-metadata-extended-information)). |

#### Encrypted variant

| Name               | Type       | Length in bytes |
| ------------------ |:----------:|:---------------:|
| Magic bytes        | 0x7A666666 | 4               |
| Header length      | uint64     | 8               |
| Header version     | uint8      | 1               |
| File number        | uint64     | 8               |
| Encrypted data     | bytes      | variable        |

### File metadata extended information

Keys are strings and values could be any type which are listed at the [Encoding](https://zff.dev/docs/encoding) section and containing a "type identifier".
See the table at [Encoding](https://zff.dev/docs/encoding) for further information about the encoding of values with an identifier.

The table shown below is not exhaustive and can be extended as desired. In particular, Apple's MDItems cannot all be listed in this documentation.
In principle, any key-value pairs can be stored here.
Some are predefined (e.g. UID or GID) to ensure a certain compatibility between individual implementations.
These predefined key-values should not be deviated from to ensure a certain standard across multiple tools.

| Key              | Type | Description                                             | Available on |
| ---------------- |:----:|:--------------------------------------------------------|:------------:|
| atime            | uint64   | Corresponds to the **atime** field of stat on Unix platforms and the **ftLastAccessTime** field on Windows platforms. The data is representated as an unix timestamp. | Unix / Windows |
| mtime            | uint64   | Corresponds to the **mtime** field of stat on Unix platforms and the **ftLastWriteTime** field on Windows platforms. The data is representated as an unix timestamp. | Unix / Windows |
| ctime            | uint64   | Corresponds to the **ctime** field of stat on Unix platforms and the **ftLastWriteTime** field on Windows platforms. The data is representated as an unix timestamp. | Unix / Windows |
| btime            | uint64   | Corresponds to the **btime** field of statx on Linux kernel starting from to 4.11, the birthtime field of stat on other Unix platforms, and the **ftCreationTime** field on Windows platforms. The data is representated as an unix timestamp. | Unix / Windows |
| devid            | uint64   | The ID of the device which has contained the file.\*    | Unix         |
| inode            | uint64   | The inode number of the file.                           | Unix         |
| mode             | uint32   | The permissions of the file. Will be stored as decimal value, following the [layout of POSIX types and modes](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/sys_stat.h.html). | unix         |
| uid              | uint64   | The user id of the file.                                | Unix         |
| gid              | uint64   | The group id of the file.                               | Unix         |
| dwFileAttributes | uint32   | The value of the dwFileAttributes field.                | Windows      |
| \<Apple kMdItem\>| bytes    | See [Apple filesystem metadata](#apple-filesystem-metadata) for additional information and have a look at the [Apple documentation](https://developer.apple.com/documentation/coreservices/file_metadata/mditem). | MacOS |
| ua               | String   | "ua" stands for "unaccessable file". E.g. if you don't have enough permissions to read the content of a file, but can read the appropriate metadata (e.g. uid, gid, ...) then you should set use this key. The appropriate value is an empty String or a String which contains the path of the file which could not be read. | All |
| Posix ACLs       | uint32   | See [Posix ACL](#posix-acl) for additional information how to store those. | Unix |

#### Posix ACL

Posix ACL are stored similarly to the beginning of the output of the "getfacl" command -
the Qualifier is the Key and the permissions the appropriate value. The key is preceded by an "acl"
so that it is obvious that it is an acl.  
The following examples show you how ACLs are stored:
| Key                  | example value | Description |
| -------------------- | ----- | ------------------- |
| acl:user:1002        | 4     | "r--" -> Read-only access |
| acl:mask             | 7     | "rwx" -> Read, Write, Execute |
| acl:group:1001       | 6     | "rw-" -> Read and Write access |

With Default ACL, only a "d" is placed before the actual ACL:

| Key                 | example value  |
| ------------------- | ------ |
| acl::d:user:1003    | 4      |

#### Apple filesystem metadata
Especially MacOS (and maybe iOS) uses extended attributes to store additional metadata for files in the filesystem.  
Such metadata are known as "kMD-Items", an example attribute name is "com.apple.metadata:kMDItemWhereFroms".  
Such items are generally stored as key:value pairs. The key is the attribute name (e.g. "com.apple.metadata:kMDItemWhereFroms"), 
the value is the appropriate value. In some cases, the value stored as a string, in other cases, the value is stored as a bplist.  
To avoid different types in zff, the value is always stored as a byte array.

##### Example keys

| Key                  | example value | 
| -------------------- | ----- |
| com.apple.metadata:kMDItemWhereFroms | bytes |
| com.apple.metadata:kMDItemDownloadedDate | bytes |
| com.apple.quarantine | \<bytes of "0083;6565af15;Safari;10B4DE1E-C1AB-4A5D-B6C5-8F83F8A938CE"\> |

### File type flags

| flag value | description  |
| ---------- |:------------:|
| 1          | file         |
| 2          | directory    |
| 3          | symlink      |
| 4          | hardlink     |
| 5          | special file |


![File header version 1](/images/header_layout/zff_v2_file_header_layout.png)

## Object header

# Version 2

### Unencrypted variant

| Name                  | Type       | Length in bytes | Optional     | description     |
| --------------------- |:----------:|:---------------:|:------------ |:----------------|
| Magic bytes           | 0x7A66664F | 4               |              | Start value to identify the header.  |
| Header length         | uint64     | 8               |              | The length of the header in bytes, beginning with the number of magic bytes.   |
| Header version        | uint8      | 1               |              | The header version.       |
| Object number         | uint64     | 8               |              | The number of this object, first object starts with 1.                        |
| Flags                 | uint8      | 1               |              | flag to identify, if an encryption header is present - see [encryption flag](#encryption-flag) for more information. |
| Encryption header     | object     | variable        | :ballot_box_with_check: |The encryption header (if present). This header is **optional**. For further information about this header, see [encryption header](#encryption-header-layout). |
| Chunk size            | uint64     | 8               |              | The target chunk size for the data. 32768 bytes is the default value and a good compromise between image/file size, the compression ratio and the reading/writing performance. However, this value represents the size of the data that is read at once and stored in a chunk. Since the data in the chunk may still be compressed and encrypted, this value may differ from the "real" chunk size. See also [Chunking](https://zff.dev/docs/chunking) |
| Compression header    | object     | 15              |              | The compression header contains several information about the used compression algorithm for this object. See [compression header](#compression-header-layout) for more details. |
| Description header    | object     | variable        |              | The description header contains optional information about the case and the acquistion (e.g. "case number, examiner name, acqusition dates", ...). See [description header](#description-header-layout) for details. Description header version 2 has to be used here. |
| Object type           | uint8      | 1               |              | The type of this object. See [Object type](#object-type) for further information.   |

### Encrypted variant

| Name               | Type       | Length in bytes |
| ------------------ |:----------:|:---------------:|
| Magic bytes        | 0x7A66664F | 4               |
| Header length      | uint64     | 8               |
| Header version     | uint8      | 1               |
| Object number      | uint64     | 8               |
| encryption flag    | uint8      | 1               |
| Encryption header  | object     | variable        | 
| Encrypted data     | bytes      | variable        |

### Object Type

| flag value | description       |
| ---------- |:-----------------:|
| 0          | physical dump     |
| 1          | logical container |
| 2          | virtual object    |
| 3          | virtual logical object |

### Object Flags

| flag value | description                 |
| ---------- |:---------------------------:|
| 00000000   | No flag is set              |
| 00000001   | encryption flag is set      |
| 00000010   | hash value signature flag is set |

### Chunk Flags

| flag       | value                                                                                                                   |
| ---------- |:-----------------------------------------------------------------------------------------------------------------------:|
| 0x00000001 | The flag is set to 1 if the content of this chunk is incomplete due to read errors of the input medium (I/O read error).|
| 0x00000010 | The flag is set to 1 if the data in this chunk was compressed.                                                          |
| 0x00000100 | This flag can be set if the chunked data consists of the same byte (e.g. if all data within this chunk is 00, or FF). The chunk itself then contains exactly this one byte and also has a length of only one byte. The original size of the chunked data has to be exactly the target chunk size. This can increase the read or write speed under certain circumstances. |                                                        |
| 0x00001000 | This flag is set, if the chunk is a duplication of another chunk. In this case, the chunk data contains 8 bytes (of the appropriate chunk number). If both, the 'same byte flag' and this flag could be set, the 'same byte' flag is set.
| 0x00010000 | This flag is set, if the chunk data are encrypted.
| 0x00100000 | This flag is set, if the appropriate file is empty. This ensures that every (zff) file contains at least one chunk. In this case, xxhash is zero, size is zero and no other flag is set.|
| 0x01000000 | This flag is set, if the chunk is a virtual chunk. Such chunks are used e.g. for padding in virtual objects. The data of such chunks are not part of any physical nor logical object. |

### Chunk Header Map

#### Version 1

| Name              | Type            | Length in bytes       | description       |
| ----------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes       | 0x7a666678      | 4                     | Start value to identify the structure.    |
| Structure length  | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version | uint8           | 1                     | The structure version. |
| Object number     | uint64          | 8                     | The number of the appropriate object for this map |
| ChunkMap (HashMap)| \<uint64,sizeof(ChunkHeader)\> | no of chunks * 2 * 8  | Sorted (by chunk number) HashMap. Key is the chunk number, value is the appropriate offset (of the appropriate segment). |

### Chunk Header

#### Version 2

| Name              | Type            | Length in bytes       | description       |
| ----------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes       | 0x7a666643      | 4                     | Start value to identify the header.    |
| Header length     | uint64          | 8                     | The length of the header in bytes, beginning with the number of magic bytes.    |
| Header version    | uint8           | 1                     | The heaeder version. |
| Offset            | uint64          | 8                     | The offset of the appropriate segment, where the chunk data can be found. |
| Size              | uint64          | 8                     | The chunk size. |
| Flags             | uint8           | 1                     | The flags of the appropriate chunk. |
| IntegrityHash     | uint64          | 8                     | The xxhash of the chunk data. |


### Chunk Samebytes Map

#### Version 1

| Name              | Type            | Length in bytes       | description       |
| ----------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes       | 0x7a666653      | 4                     | Start value to identify the structure.    |
| Structure length  | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version | uint8           | 1                     | The structure version. |
| Object number     | uint64          | 8                     | The number of the appropriate object for this map |
| ChunkMap (HashMap)| \<uint64,uint8\> | no of chunks * (8+1) | Sorted (by chunk number) HashMap. Key is the chunk number, value is the appropriate samebyte value. |

### Chunk Deduplication Map

#### Version 1

| Name              | Type            | Length in bytes       | description       |
| ----------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes       | 0x7a666644      | 4                     | Start value to identify the structure.    |
| Structure length  | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version | uint8           | 1                     | The structure version. |
| Object number     | uint64          | 8                     | The number of the appropriate object for this map |
| ChunkMap (HashMap)| \<uint64,uint64\> | no of chunks * 2 *   | Sorted (by chunk number) HashMap. Key is the chunk number, value is the appropriate duplicated chunk number. |

### Encrypted Map(s)

| Name              | Type            | Length in bytes              | description       |
| ----------------- |:---------------:|:----------------------------:|:------------------|
| Magic bytes       | \<Magic bytes of the appropriate map type\>      | 4                     | Start value to identify the structure.    |
| Structure length  | uint64                                         | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version | uint8                                          | 1                     | The structure version. |
| Object number     | uint64                                         | 8                     | The number of the appropriate object for this map |
| Encrypted blob    | bytes                                          | variable              | Encrypted data blob.    |


## Virtual object map

### Version 1

#### Unencrypted variant

| Name                | Type            | Length in bytes       | description       |
| ------------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes         | 0x7a666631      | 4                     | Start value to identify the structure. |
| Structure length    | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version   | uint8           | 1                     | The structure version. |
| Number of offsetmaps| uint64          | 8                     | The number of offsetmaps (sorted). |
| OffsetMap(s)(BTreeMap)| \<uint64,(uint64, uint64)\> | no of offsets * 3 * 8  | Sorted (by data offsets) HashMaps (=BTreeMap). Key is the original data offset, value is a tuple of the appropriate (Segment number, offset number) of the appropriate VMI. |

#### Encrypted variant

| Name                | Type            | Length in bytes       | description       |
| ------------------- |:---------------:|:---------------------:|:------------------|
| Magic bytes         | 0x7a666631      | 4                     | Start value to identify the structure. |
| Structure length    | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version   | uint8           | 1                     | The structure version. |
| Encrypted Blob      | bytes           | variable              | Encrypted data blob. |


## Virtual mapping information (VMI)

### Version 1

#### Unencrypted variant

| Name               | Type            | Length in bytes       | description       |
| ------------------ |:---------------:|:---------------------:|:------------------|
| Magic bytes        | 0x7a666676      | 4                     | Start value to identify the structure.    |
| Structure length   | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version  | uint8           | 1                     | The structure version. |
| object number      | uint64          | 8                     | The number of the affected object of the chunk. This is necessary for encrypted chunks. |
| Start chunk number | uint64          | 8                     | The number of the first affected chunk.
| Chunk offset       | uint64          | 8                     | The appropriate offset where you should start to read inside of the chunk. |
| Length             | uint64          | 8                     | The length of this part. The length can be greater than the appropriate size of the chunk and overlaps to the next chunk(s). |

#### Encrypted variant

| Name               | Type            | Length in bytes       | description       |
| ------------------ |:---------------:|:---------------------:|:------------------|
| Magic bytes        | 0x7a666676      | 4                     | Start value to identify the structure.    |
| Structure length   | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version  | uint8           | 1                     | The structure version. |
| Encrypted Blob     | bytes          | variable               | Encrypted data blob. |

## Virtual logical file map (VLFM)

### Version 1

#### Unencrypted variant

| Name               | Type            | Length in bytes       | description       |
| ------------------ |:---------------:|:---------------------:|:------------------|
| Magic bytes        | 0x7a666637      | 4                     | Start value to identify the structure.    |
| Structure length   | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version  | uint8           | 1                     | The structure version. |
| Extends            | BTreeMap\<uint64, VLFE\>          | variable                     | a mapping from virtual file offset to original file offsets |

#### Encrypted variant

| Name               | Type            | Length in bytes       | description       |
| ------------------ |:---------------:|:---------------------:|:------------------|
| Magic bytes        | 0x7a666637      | 4                     | Start value to identify the structure.    |
| Structure length   | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes.    |
| Structure version  | uint8           | 1                     | The structure version. |
| Encrypted Blob     | bytes          | variable               | Encrypted data blob. |

## Virtual Logical File Extent (VLFE)

### Version 1

#### Unencrypted variant

| Name                 | Type            | Length in bytes       | description       |
| ------------------   |:---------------:|:---------------------:|:------------------|
| Magic bytes          | 0x7a666638      | 4                     | Start value to identify the structure.    |
| Structure length     | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes. |
| Structure version    | uint8           | 1                     | The structure version. |
| Source object number | uint64          | 8                     | The appropriate source object of the underlying data. |
| Source file number   | uint64          | 8                     | The appropriate source file number of the underlying data (in case that the source object is a physical object, the filenumber should be 0). |
| Source offset        | uint64          | 8                     | The source offset of the underlying file. This is relative to the start of the file, not to the appropriate segment. |
| Length               | uint64          | 8                     | The length of the appropriate data section. |

#### Encrypted variant

| Name               | Type            | Length in bytes       | description       |
| ------------------ |:---------------:|:---------------------:|:------------------|
| Magic bytes        | 0x7a666638      | 4                     | Start value to identify the structure. |
| Structure length   | uint64          | 8                     | The length of the structure in bytes, beginning with the number of magic bytes. |
| Structure version  | uint8           | 1                     | The structure version. |
| Encrypted Blob     | Bytes           | variable              | Encrypted data blob. | 