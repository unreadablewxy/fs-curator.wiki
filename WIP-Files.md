Whenever new files are detected by hoppers, they are imported into the mono-collection first and then offered to the various stores. Whenever a file being imported is deemed too similar to an existing file, the import process is aborted and a "Work in progress" file is created. This is the service's way of eliciting instructions from the operator regarding what to do with the conflicting files.

When instructions are given for every conflict, save the file and rename it to have an extension of ".continue". The daemon will then pick up the file and continue the import process.

WIP files are ini files with two sections.

### Conflicts

This section will list every file experiencing a conflict, be it binary checksum or perceptual hash similarity. The operator is required to replace the comments in each line with a conflict resolution option:

* peer checksum - This means that several files being imported seems to be the same. The correct response is to `drop` one and delete the entry for the other.
* checksum - This means a file in the mono-collection appears to be the same as this file. The correct response here is to `drop` the file or specify `combine`.
* perceptual - The graphical file appears to be visually similar to a file that exists in the mono-collection. In addition to the options available to `checksum` conflicts. This conflict may be dismissed entirely with `ignore`.

### Properties

These are values important to state tracking. It is best they remain unchanged unless you know what you're doing.