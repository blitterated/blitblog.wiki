`tree` allows you to ignore files and directories with the `-I` switch. But this is broken for sub directories. Since Bulma is in a sub-module that's in a subdirectory of `assets/`, I have to use the following workaround.

```sh
tree -I "assets|resources|public"; tree -I bulma assets
```

Same issue, no answers:

* [Exclude subdirectory pattern for the tree command not working](https://unix.stackexchange.com/questions/537321/exclude-subdirectory-pattern-for-the-tree-command-not-working?rq=1)
* [Exclude sub-directories from tree output](https://unix.stackexchange.com/questions/412059/exclude-sub-directories-from-tree-output?noredirect=1&lq=1)
* [How can a subdirectory such as docs/subdoc/ be excluded?](https://unix.stackexchange.com/questions/47805/how-do-we-specify-multiple-ignore-patterns-for-tree-command#comment740475_47806)
