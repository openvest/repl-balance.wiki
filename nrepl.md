# nrepl Server

To have an `nrepl server` with `repl-balance` readline goodness try this in your `deps.edn`:

```edn
 :aliases {:repl/balance {:extra-paths ["repl"]
                          :extra-deps  {com.openvest/repl-balance {:mvn/version "0.2.102"} ;; <= or later?
                                        nrepl/nrepl               {:mvn/version "1.1.1"}
                                        cider/cider-nrepl         {:mvn/version "0.50.2"}}
                          :main-opts   ["-m" "nrepl.cmdline"
                                        "--middleware" "[cider.nrepl/cider-middleware]"
                                        "-i"
                                        "-f" "repl-balance.main/-main"]}
           :repl         {:extra-paths ["repl"]}
...
```

You can then connect to that server using standard tools like emacs `cider-connect`

# nrepl Client

Services have not been written for these REPLs yet!!

But you can use the `repl-balance.clojure.service.simple` service in the meantime.

> [!Note]
> The current roadmap includes adding a built-in nrepl-client and attempting to create a fast starting nrepl-client with GraalVM
