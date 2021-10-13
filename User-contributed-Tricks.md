# Timestamp on Save ([@alanz](https://github.com/alanz))

In your emacs configuration, add:

```elisp
(require 'time-stamp)
(add-hook 'write-file-functions 'time-stamp) ; update when saving
```

Then the :head entry for the template changes to

         :head "#+TITLE: ${title}\nTime-stamp: <>\n"

So long as `Time-stamp: <>` appears in the first 8 lines of the entry, it will be updated on save.

# Modification time annotation in `org-roam-node-find` ([@minad](https://github.com/minad/))

For each node we can show the modification time with [Marginalia](https://github.com/minad/marginalia).

```elisp
(setq org-roam-node-display-template
      (concat "${title:80} " (propertize "${tags:20}" 'face 'org-tag))
      org-roam-node-annotation-function
      (lambda (node) (marginalia--time (org-roam-node-file-mtime node))))
```