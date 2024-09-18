
## repl-balance commands into emacs
When using repl-balance there is a file with long history in `.rebel_readline_history`.  This file is invaluable as it has a long history often spanning thousands of commands.  This is a vast difference from emacs or cursive where the command history is gone after a session ends.

While working with emacs, you have have emacs load commands from that history, most often into a working clj(s) file.

A complete elisp function would be more complex but a simple function to load the last command from the repl-balance history file into emacs would be something like:

```elisp
(defun repl-balance-history ()
    (interactive)
    (with-temp-buffer
      (insert-file-contents "../.rebel_readline_history")
      (goto-char (point-max))
      (forward-line -1)
      (setq hist (replace-regexp-in-string
                  "\\\\n" "\n"
                  (buffer-substring-no-properties
                   (+ 14 (line-beginning-position))
                   (line-end-position)))))
    (push-mark (point))
    (insert hist))
```
From within emacs, eval the above in your *scratch* buffer and then just `Alt-x repl-balance-history` and you've got the last file.

Note that if it doesn't work, there directory of the history file is hard coded and you may need to adjust.  (any contribution of a more proper elisp would be greatly appreciated as that is not my groove)