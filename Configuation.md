# Config file

In `~/.clojure/repl_balance.edn` you can provide a map with the
following options:

```
:key-map         - either :viins or :emacs. Defaults to :emacs

:key-bindings    - map of key-bindings that get applied after all other key 
                   bindings have been applied

:widgets         - list of widgets (actions) that can be bound to keys

:color-theme     - either :light-screen-theme or :dark-screen-theme

:highlight       - boolean, whether to syntax highlight or not. Defaults to true

:completion      - boolean, whether to complete on tab. Defaults to true

:eldoc           - boolean, whether to display function docs as you type.
                   Defaults to true

:indent          - boolean, whether to auto indent code on newline. Defaults to true

:redirect-output - boolean, rebinds root *out* during read to protect linereader
                   Defaults to true
                   
```

## How do I default to vi bindings?

In `~/.clojure/repl_balance.edn` put

```
{:key-map :viins}
```

## Key binding config

You can configure key bindings in the config file.

Example:

```edn
{ 
...
:key-bindings { :emacs [["^D" "clojure-doc-at-point"]
                        ; ignore ctrl-shift right and left arrow in windows and linux
                        ["^[[1;6C" "beep"] 
                        ["^[[1;6D" "beep"]
                        ; ignore shift up and down arrows
                        ["^[[1;5A" "beep"]
                        ["^[[1;5B" "beep"]
                        ; ignore alt arrows
                        ["^[[1;3A" "beep"] 
                        ["^[[1;3B" "beep"]
                        ["^[[1;3C" "beep"] 
                        ["^[[1;3D" "beep"]
                        ; ignore alt-ctrl up and down arrows
                        ["^[[1;7A" "beep"] 
                        ["^[[1;7B" "beep"]] 
                :viins [["^J" "clojure-force-accept-line"]] }
}
```

Serialized keybindings are tricky and the keybinding strings are translated with
`org.jline.keymap.KeyMap/translate` which is a bit peculiar in how it translates things.

If you want literal characters you can use a list of chars or ints i.e
`(\\ \d)` instead of the serialized key names. So you can use `(4 4)` inplace of `"^D^D"`.

The best way to look up the available widget names is to use the `:repl/key-bindings`
command at the REPL prompt.

JLine handles control characters and
alphanumeric characters quite well but if you want to bind special
characters you shouldn't be surprised if it doesn't work.

> [!TIP]
> machines, keyboards and operating systems vary in they way they create key signals.
> In osx or linux you can find that codes are being sent from the bash command line with the `showkey`command.

