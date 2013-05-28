If you are modifying code in one of the builtin classes, such as str you will need to follow one more step in addition to the items outlined [Skulpt Developer Docs](http://www.skulpt.org/static/developer.html).

1. modify the source 
2. run dist (make sure you have the GitPython lib installed)
`./m dist`
now you can run your test:
`./m run mystr.py`

