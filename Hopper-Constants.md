Named capture can not serve as complete replacements for `source_name`, `source_stem`, and `source_path` because some times a value can not be extracted from a path. But rather the path's location implies something about the files placed into it.

Hopper constants fills this gap by allowing a hopper to bind whatever value it wants to a property name that can then be used to generate a path. They behave the same as named capture groups and can be saved on the groups via the `save` hopper configuration.

Hopper constants are defined via the following syntax in config files
```
[hopper]
%NAME = value
```

## Example

The following configuration ingests images in two ways, as single pictures or as part of a zip file.
* The former is expected to be loose pictures
* The later is expected to be pages of a book

```
[hopper]
path = /home/user/download
include = file_name /(.+?)\.(?:jpe?g|gif|a?png|bmp)$/i name
store = pictures
%kind = picture
save = title
save = kind

[hopper]
path = /home/user/download
include = file_stem /(.+?)(?:\s*\((?:.+?)\))?$/i title
include = file_extension zip
transform = unzip
store = books
%kind = page
save = title
save = kind
```

Here's the relevant store configs

```
[store]
name = pictures
include = %kind picture
include = file_extension /^(?:jpe?g|gif|a?png|bmp)$/i
path = /home/user/pictures/{group_id}-{index}.{file_extension}

[store]
name = books
include = %kind page
include = file_extension /^(?:jpe?g|gif|a?png|bmp)$/i
path = /home/user/books/{title}/{index}.{file_extension}
```

During normal ingestion files will be correctly routed to both without the need to define the `kind` attribute. However, this becomes useful when the stores must be rebuilt. At which point the `kind` and `title` values will be available for path formatting.