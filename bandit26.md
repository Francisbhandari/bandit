# Opening different shells in vim

With no arguments, `:terminal` opens the default shell in vim.

If we are presented with a situation requiring different shells, we may use these:

```vim
:terminal bash
:terminal zsh
:terminal sh
:terminal fish
:terminal python      #not exactly a shell
:terminal node        #not exactly a shell
```

A good habit is to specify the full path to the shell program
```vim
:terminal /bin/bash
```

Shell arguments can also be passed like
```vim
:terminal bash -l
:terminal bash -c ls      #This exits right after running ls, since `-c` executes one command and quits
```

## Configure default shell
```vim
:set shell=/bin/bash
```
Note: This setting only affects `:terminal` when called with no program name, it has no affect to explicit calls like `:terminal zsh`


## Checking the current shell
```vim
:set shell?
```
