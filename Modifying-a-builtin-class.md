If you are modifying code in one of the builtin classes, such as str you will need to follow one more step in addition to the items outlined in the [Skulpt Developer Docs](Developer Docs).

1. modify the source 
2. run dist (make sure you have the GitPython lib installed)
```sh
./m dist
```
now you can run your test:
```sh
./m run mystr.py
```

