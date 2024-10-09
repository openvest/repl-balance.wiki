# :repl/commands

# Commands

repl-balance has a command system. If the line starts with a "repl" namespaced keyword then the line-reader will attempt to interpret it as a command.

Type :repl/help or :repl TAB to see a list of available commands.

You can add new commands by adding methods to the repl-balance.commands/command multimethod. You can add documentation for the command by adding a method to the repl-balance.commands/command-doc multimethod.

You can see in the examples below how you only need basic clojure skills to extend your repl with new abilities.  No elisp, vimscript, lua, kotlin or other language needed to enhance your repl. (see: Creating your own commands below)

## Default commands
```
Available Commands:
 :repl/help
     Prints the documentation for all available commands.
 :repl/key-bindings
     With an argument displays a search of the current key bindings
     Without any arguments displays all the current key bindings
 :repl/quit
     Quits the REPL. This may only work in certain contexts.
 :repl/set-color-theme
     Change the color theme to one of the available themes:
     (:dark-screen-theme :light-screen-theme :neutral-screen-theme)
 :repl/set-key-map
     Changes the key bindings to the given key-map. Choose from: (:dumb :emacs :vicmd :viins)
 :repl/toggle-color
     Toggle ANSI text coloration on and off.
 :repl/toggle-completion
     Toggle the completion functionality on and off.
 :repl/toggle-eldoc
     Toggle the auto display of function signatures on and off.
 :repl/toggle-highlight
     Toggle readline syntax highlighting on and off.  See
     `:repl/toggle-color` if you want to turn color off completely.
 :repl/toggle-indent
     Toggle the automatic indenting of Clojure code on and off.
 :repl/widgets
     list currently registered widgets.
        Widgets are typically bound to keys so look for the widget with:
        ":repl/key-bindings <widget-name>"
```
## Creating your own commands
### Simple commands
The commands namespace has an `add-command` function.  These commands take no arguments. An example of a useful command to add that would display the current namespace is:
```clojure
(require '[repl-balance.commands :as commands])
(commands/add-command
  :repl/pwd
  #(prn (System/getProperty "user.dir"))
  "Show current working dir")
```
You can add this to your own `user.clj` startup file and always have `:repl/pwd` at your fingertips.  You can easily extend that to any system property that you want, e.g. java-version platform etc.
### Commands with arguments
Commands like `:repl/key-bindings` allow an additional argument to filter the results.  These are created with at different pair of fuctions.

This example would add a `:repl/ls` to list the current directory.

```clojure
(defmethod commands/command :repl/ls [[_ dir]]
  (let [dir (or dir ".")]
    (->> (file-seq (clojure.java.io/file (str dir)))
         (filter #(and (.isFile %)
                       (nil? (re-find #"/\\." (str %)))))
         (mapv str)
         clojure.pprint/pprint)))
(defmethod commands/command-doc :repl/ls [_] "list files for a directory")
```
With that in your setup `:repl/ls src` would give a listing of the `src` subdir.  You could change that to use "tree" in linux or any other tool to assist in the viewing of a file list.

