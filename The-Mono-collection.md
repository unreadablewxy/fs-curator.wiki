> This article is WIP, expect informal language and vague descriptions

In some ways, the mono-collection vs views philosophy is an old idea made new.

* Keep all data in a single location, creating read-only "copies" for people to interact with.
* Should a copy ceases to be useful or becomes corrupted, destroy it or recreate based on new rules.

The mono-collection is designed to be human operable. However given its importance, an operator must be aware of the service's guarantees and expectations whilst making changes.
* The system effectively never delete files from the mono-collection.
* The system gracefully degrade in the case of operator error.
* Logs will clearly indicate when an integrity requirement is violated.

## The by-id directory

Serving as the deduplication index. This directory contains hard links of all files in the mono-collection.

* Files are named as `SIZE_CHECKSUM.EXTENSION`
* Any file not hard linked to this directory will not participate in binary deduplication
* Patrolling this directory (with `curator -p by-id`) will correct inconsistencies in:
    * File size
    * Checksum
    * Extension
    * Perceptual hash

## The by-order directory

Global ordering and related-files grouping is implemented by this index.

* Files are pathed as `GROUP_ID/INDEX` (without extensions)
* This index exists to allow related files to be quickly found by their numeric IDs
* Each group directory holds its properties as xattrs or ADS'
    * Windows users can edit the ADS' directly with notepad like one would with any file `notepad FILE_PATH:user.ATTRIBUTE`
    * *nix users can interact with xattrs using `getfattrs` `setfattrs` from the shell
* Files that does not appear in this index does not participate in perceptual hash deduplication
* Files missing group data can not participate in group merging
* Incorrectly set group IDs will cause the wrong group to be merged
* Patrolling this directory (with `curator -p by-order`) will correct inconsistencies in:
    * Non-contiguous file indices
    * Group ID
    * Index

## The cache directory

The root of all ephemeral data, it is perfectly safe to delete any descendent of this directory

### The cache/thumbnails directory

All thumbnails generated are eventually linked to a file from this directory.

* Files are named as `{GROUP_ID}-{INDEX}-{ASPECT_W}x{ASPECT_H}p{RESOLUTION}q{QUALITY}.{png|jpeg}`
    * Without the curly brackets `{}`

### The phash cache file

This binary file contains the the PHashes of all files keyed by their group ID & index

Format is as follows:
* uint64_t magicNumber = 0x98870057b47df89
* Entries[]
    * uint32_t groupID
    * uint32_t index
    * uint64_t PHash

The values in this file are ignored for groups whose directory, the immediate children of the `by-order` index, is modified more recently than this file. So it is important the filesystem correctly record directory `mtime` when their descendants change