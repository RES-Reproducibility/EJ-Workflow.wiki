Q: an author has included all required libraries in a folder `ADO-FILES` in their replication package. How can I make sure that stata will use those, instead of other versions which are installed in my computer? I have noted that this is what is currently happening.


Before you run the code of the package, you need to _purge_ the list of directories where stata will look for packages. this piece of code will achieve that, so execute this:

```
tokenize `"$S_ADO"', parse(";")
while `"`1'"' != "" {
  if `"`1'"'!="BASE" cap adopath - `"`1'"'
  macro shift
}
adopath ++ "path/to/their/ADO-FILES"
```

where the first part clears out the list, where the `adopath ++ ` means to add to the `adopath` the following location.


There is comprehensive guidance on this issue provided by Julian Reif [here](https://julianreif.com/guide/#libraries).