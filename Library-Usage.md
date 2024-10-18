repl-balance is menant to be a user system but since you asked about the library (well you clicked on it anyway)


## Quick Lay of the land

You should look at `repl-balance.clojure.main` and `repl-balance.core`
to give you top level usage information.

The core of the functionality is in
`repl-balance.clojure.line-reader` everything else is just support.


## Quick Usage

These are some quick examples demonstrating how to use the repl-balance
API.

The main way to utilize this readline editor is to replace the
`clojure.main/repl-read` behavior in `clojure.main/repl`.

The advantage of doing this is that it won't interfere with the input
stream if you are working on something that needs to read from
`*in*`. This is because the line-reader will only be engaged when the
REPL loop is reading.

Example:

```clojure
(repl-balance.core/with-line-reader
  (repl-balance.clojure.line-reader/create
    (repl-balance.clojure.service.local/create))
  (clojure.main/repl
     :prompt (fn []) ;; prompt is handled by line-reader
     :read (repl-balance.clojure.main/create-repl-read)))
```

Another option is to just wrap a call you your REPL with
`repl-balance.core/with-readline-in` this will bind `*in*` to an
input-stream that is supplied by the line reader.

```clojure
(repl-balance.core/with-readline-in
  (repl-balance.clojure.line-reader/create
    (repl-balance.clojure.service.local/create))
  (clojure.main/repl :prompt (fn[])))
```

Or with a fallback:

```clojure
(try
  (repl-balance.core/with-readline-in
    (repl-balance.clojure.line-reader/create
      (repl-balance.clojure.service.local/create))
    (clojure.main/repl :prompt (fn[])))
  (catch clojure.lang.ExceptionInfo e
    (if (-> e ex-data :type (= :repl-balance.jline-api/bad-terminal))
      (do (println (.getMessage e))
        (clojure.main/repl))
      (throw e))))
```
