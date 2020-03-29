For ease of use, configs are ini files. Some properties may be duplicated to specify multiple values.

The curator formats strings using `libfmt`. See its [format string syntax](https://fmt.dev/latest/syntax.html) for help on how to write formats.
### Common config properties

These properties are common to `hopper`, `transform`, and `store` configurations.

| Name    | Multi | Format | Description
| :-----: | :---: | :----: | :------------------------------------------------
| include | Yes   | `property_name Value\|Regex` | Tests that a specific contextual property of a file is equal to a value or matches a regex. A file must pass all include tests.
| exclude | Yes   | `property_name Value\|Regex` | The opposite of `include`. Except a file is excluded if any exclusion rule is matched.

Testable properties:

    * source_type - What triggered the workflow, "directory" or "file"
    * source_path - The full path to the file or directory that triggered the workflow
    * source_name - The name of the file that triggered the workflow
    * source_stem - Same as `source_name` but without file extensions
    * file_path - The full path of the individual files being considered, if the original file is an archive, this will bind to the extracted files

### Hopper config

| Name      | Multi | Format | Description
| :-------: | :---: | :----: | :----------------------------------------------
| path      | No    | `Path` | The path to the directory that should be watched for changes. Note that a change will only trigger the first hopper to match it.
| transform | Yes   | `Text` | A name of a transform appropriate for files matched by this hopper.
| store     | Yes   | `Text` | A name of a store to which files should be offered.
| save      | Yes   | `Text` | A name of a property to save on the group that would be created for this file/directory/archive.

### Transform config

| Name      | Multi | Format | Description
| :-------: | :---: | :----: | :----------------------------------------------
| name      | No    | `Text` | A unique name so it can be referenced from hoppers.
| exec      | No    | `Path` | The path to the executable to invoke.
| args      | No    | `Text` | The format of the arguments to pass to the executable.
| consume   | No    | `Bool` | If `yes` or `true`, deletes the `{from}` file if the command does not

Available fields for `args`:

    * {from} - The path of the file to process
    * {to} - The path to the directory to where outputs should be emitted
    * {source_path} - The full path to the file or directory that triggered the workflow

### Store config

| Name                 | Multi | Format   | Description
| :------------------: | :---: | :------: | :----------------------------------------------
| name                 | No    | `Text`   | A unique name so it can be referenced from hoppers.
| path                 | No    | `Text`   | The format of presented file paths
| thumbnail_resolution | No    | `Number` | The maximum number of pixels per side of a thumbnail
| thumbnail_path       | No    | `Text`   | The format of thumbnails paths for presented files
| transfer_method      | No    | `Text`   | How the store accept files, `link` (default) for hard links, `symblink` for symbolic links, and `copy` for copy the file. Note that the service does not check whether hard links are supported and will promptly fail if the destination is not on the same file system

Available fields for `path` and `thumbnail_path`:

    * {source_name} - The name of the original file/directory
    * {source_stem} - The name of the original file/directory without extensions
    * {file_name} - The name of the file being projected
    * {file_stem} - The name of the file being projected without extensions
    * {file_extension} - The extension of the file (if any) without the dot
    * {group_id} - The numeric id unique to the file's group
    * {index} - The numeric (one based) id unique to the file within its group

### Service config

| Name                 | Multi | Format   | Description
| :------------------: | :---: | :------: | :----------------------------------------------
| collection_path      | No    | `Path`   | The location where index directories are stored. This must reside within the same filesystem as the stores and must never be deleted.
