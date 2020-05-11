> This article is WIP, expect informal language and vague descriptions

# The Mono Collection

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
* Patrolling this directory (with `curator -p by-id`) will correct errors in:
    * File size
    * Checksum
    * Extension
    * Perceptual hash

## The by-order directory

Global ordering and related-files grouping is implemented by this index.

* Files are pathed as `GROUP_ID/INDEX` (without extensions)
* This index exists to allow related files to be quickly found
* Patrolling this directory (with `curator -p by-order`) will correct errors in:
    * Non-contiguous file indices
    * Group ID
    * Index

## The thumbnails directory

All thumbnails generated are eventually linked to a file from this directory.

* Files are named as `GROUP_ID-INDEX.png`
* Only PNG thumbnails are currently supported (though JPEG & APNG support are planned)
