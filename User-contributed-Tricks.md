# Timestamp on Save ([@alanz](https://github.com/alanz))

In your emacs configuration, add:

```
(require 'time-stamp)
(add-hook 'write-file-functions 'time-stamp) ; update when saving
```

Then the :head entry for the template changes to

         :head "#+TITLE: ${title}\nTime-stamp: <>\n"

So long as `Time-stamp: <>` appears in the first 8 lines of the entry, it will be updated on save.