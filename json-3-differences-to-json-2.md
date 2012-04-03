Status: This isn't a complete run down of differences between json2 and json3. It's main aim is to describe the **backward incompatible** changes. Care has been taken in json3 to not gratuitously change output behaviour: only
where the utility was greatly improved and the expected usage of the old behaviour was rare.

Nomenclature: I use "json N" or "jsonN" to refer to "version N of the json tool". E.g. "json3" is the new version 3.x of the `json` tool from this repo and **NOT** some new version 3 of the JSON specification.


# '-a' output differs if output mode is json

A new rule in json3 is that "json" mode output (via `-j` or `-o json` or `-o json-N`) is always actual JSON. This was not the case in json2 with array processing output via the `-a` option.

```
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json2 -aj name
"trent"
"ewan"
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json3 -aj name
[
  {
    "name": "trent"
  },
  {
    "name": "ewan"
  }
]
```

Or without lookups it becomes a little more obvious why the json3 take on this is preferable:

```
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json2 -aj
{
  "name": "trent",
  "age": 38
}
{
  "name": "ewan",
  "age": 4
}
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json3 -aj
[
  {
    "name": "trent",
    "age": 38
  },
  {
    "name": "ewan",
    "age": 4
  }
]
```

Note that the behaviour for the default "jsony" output mode is unchanged:

```
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json2 -a name
trent
ewan
$ echo '[{"name":"trent", "age":38}, {"name":"ewan", "age":4}]' | json3 -a name
trent
ewan
```





