#### Leiningen

> [!WARNING]
> Leinigen is untested since the fork from rebel-readline.
> clojure deps.edn is the current best method for using repl-balance.


Add `[com.openvest/repl-balance "RELEASE"]` to the dependencies in your
`project.clj` then start a REPL like this:

```shell
lein trampoline run -m repl-balance.main
```

Alternatively, you can add repl-balance globally to `$HOME/.lein/profiles.clj`

```clojure
{
 ...
 :user {:dependencies [[com.openvest/repl-balance "RELEASE"]]}
}
```

Then you can call

```shell
lein trampoline run -m repl-balance.main
```

To make this less verbose you can use an alias in your `project.clj`:

```clojure
{
 ...
 :aliases {"repl-balance" ["trampoline" "run" "-m" "repl-balance.main"]}
}
```

Alternatively, you can do this globally in `$HOME/.lein/profiles.clj`:

```clojure
{
 ...
 :user {:aliases {"repl-balance" ["trampoline" "run" "-m" "repl-balance.main"]}}
}
```

Now you can start a repl-balance REPL with `lein repl-balance`.

