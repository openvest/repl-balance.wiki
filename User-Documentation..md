# Usage
You should be able to just start working at the command line and have most emacs key bindings for paredit behave properly (bug reports appreciated).
## Terminal
This **MUST** be used directly from the terminal command line.  Any other process attempting to run this as a subprocess will intercept the terminal access and make it unuseable. Thus you cannot start:

  * from cider (start from command line then "cider connect"
  * lein (use lein trampoline)
  * intellij console window

# Emacs integration
Why decide between emacs or repl-balance.  Start your repl in the terminal with an alias like "repl/balance" with nrepl and then connect to it using cider with your `cider-connect` command.
```clojure
 :aliases {:repl/balance {:extra-paths ["repl"]
                          :extra-deps  {com.openvest/repl-balance {:mvn/version "0.2.81"} ;; <= or later?
                                        nrepl/nrepl               {:mvn/version "1.1.1"}
                                        cider/cider-nrepl         {:mvn/version "0.50.2"}}
                          :main-opts   ["-m" "nrepl.cmdline"
                                        "--middleware" "[cider.nrepl/cider-middleware]"
                                        "-i"
                                        "-f" "repl-balance.main/-main"]}
           :repl         {:extra-paths ["repl"]}
...
```
There's more. Checkout the [[Emacs]] page.
