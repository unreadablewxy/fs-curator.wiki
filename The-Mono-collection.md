> This article is WIP, expect informal language and vague descriptions

In some ways, the mono-collection vs views philosophy is an old idea made new.

* Keep all data in a single location, creating read-only "copies" for people to interact with.
* Should a copy ceases to be useful or becomes corrupted, destroy it and recreate it from scratch.

The mono-collection is designed to be human operable. However given its importance, an operator must be aware of the service's expectations whilst making changes.
* First of all, unless done by the operator, the system will never delete files.
* The system is designed gracefully degrade in the case of operator error.
* Logs will clearly indicate when something is wrong.

## The by-id directory

> TODO

## The by-order directory

> TODO

## The thumbnails directory

> TODO