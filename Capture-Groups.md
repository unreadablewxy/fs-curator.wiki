The service supports using regular expression capture groups to extract pieces of source paths for use as parameters into later stages.
* Inclusion expressions of `hopper`s may bind names to their capture groups like so: `property expression group_name1 group_name2 ..`
* Inline capture group names are not supported for now.
* The names binds to the matches by position. Please be aware of this when making expressions containing alternatives.
* If two or more expressions declares capture a group named `X`, the value captured from the last expression is bound to the name.
* Captured values may be used both for formatting purposes as well as filtering. Names may not clash with existing reserved names.
* In case it wasn't obvious, capture group extraction is an all or nothing process, only the matched hopper's captured values shall be passed down.

If a file contains a hash in brackets eg: `file name [sha hash].mkv`. It can be matched by a hopper with this inclusion format.
```ini
[hopper]
include = file_path /(?<file_plain_name>[^\[]+?)\s*\[(?<file_hash>[^\]]+)\]\.mkv$/
transform = check_integrity
store = storage
```

This can be fed into a transform that would fail if the hash doesn't check out
```ini
[transform]
name = check_integrity
include = file_path /\.mkv$/
exec = /home/user/check-hash.sh
args = {from} {to} {file_hash}
```

Then used once more in the store to strip the hash away
```ini
[store]
name = storage
path = /home/user/videos/{file_plain_name}
```

To reference capture groups in comparisons, prepend the name with a `%`
```ini
include = %file_plain_name /..expression../
```

Be aware, there are no early checks to ensure the variables required by a particular component of the processing pipeline is actually available. If a value isn't available, behavior is undefined. Most likely the service will crash. More hand holding will be added in the future when it is properly designed.