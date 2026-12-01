# Runtime and executable images

## Build an executable

Create `build.lisp` and run `sbcl --noinform --script build.lisp`. Build from a fresh process and load all application dependencies before saving.

```lisp
(defun main ()
  (restart-case
      (progn
        (format t "~{~a~^ ~}~%" (rest sb-ext:*posix-argv*))
        (sb-ext:exit :code 0))
    (abort () (sb-ext:exit :code 1))))

(sb-ext:save-lisp-and-die "hello"
                         :toplevel #'main
                         :executable t
                         :save-runtime-options t)
```

Run `./hello one two` and check stdout, stderr and the exit status. `:toplevel` takes a zero-argument function. `:save-runtime-options t` preserves relevant runtime settings and causes runtime-looking arguments to be passed to the application. Choose dynamic space at build startup when using this option. Verify option-like application arguments on the actual shipped runtime. Debian SBCL 2.5.2 still processed an explicit `--dynamic-space-size` in a saved executable during testing. Prefer distinct application flags when supporting that runtime. Saving terminates the building image. With `:executable nil`, launch a saved core via `sbcl --core FILE`. Check compression support in the target runtime before requesting `:compression`.

The artifact contains an SBCL runtime and Lisp image. Build per target OS and architecture, check shared libraries and foreign dependencies, and run the binary on a representative target without the build checkout. Resolve external resources at startup. Join application threads before saving and reopen streams, sockets, and external handles after restart. `sb-ext:*save-hooks*` and `sb-ext:*init-hooks*` support lifecycle actions. Test cold startup, argument handling and failure exit codes.

## Use documented extensions

| Package | Common entry points | Practical detail |
| --- | --- | --- |
| `sb-ext` | `exit`, `posix-getenv`, `run-program`, `gc`, `get-bytes-consed`, `save-lisp-and-die` | Keep environment and process effects at entry points. Treat allocation counters as process measurements. |
| `sb-thread` | `make-thread`, `join-thread`, `make-mutex`, `with-mutex`, `make-waitqueue`, `condition-wait`, `condition-notify` | Check `:sb-thread` in `*features*` and guard condition predicates with the same mutex. Recheck in a loop after wakeup. |
| `sb-alien` | `load-shared-object`, `define-alien-routine`, `with-alien`, `make-alien`, `free-alien` | Verify the target ABI and ownership. Pair allocations with cleanup and limit pointer lifetimes. |
| `sb-posix` | `getpid`, `stat`, `stat-size` | Load with `(require :sb-posix)` before reading package-qualified forms. Handle syscall conditions. |
| `sb-bsd-sockets` | `inet-socket`, `socket-connect`, `socket-make-stream`, `socket-close` | Require the module first and explicitly manage socket and stream lifetimes. |
| `sb-gray` | `fundamental-character-output-stream`, `stream-write-char` | Implement the methods required by the stream operations you expose. |
| `sb-mop` | `class-slots`, `generic-function-methods` | Use the [MOP reference](mop.md) for extensible protocols. |

```lisp
(let ((worker (sb-thread:make-thread (lambda () (+ 20 22)) :name "example")))
  (assert (= 42 (sb-thread:join-thread worker))))
```

```lisp
(let ((process (sb-ext:run-program "printf" '("%s\\n" "hello")
                                   :search t :output *standard-output*
                                   :error *error-output* :wait t)))
  (assert (zerop (sb-ext:process-exit-code process))))
```

Use argument lists for subprocesses. For asynchronous subprocesses, coordinate stream consumption and waiting, and close owned streams. Confirm API status in the manual. An exported symbol alone does not establish a documented compatibility contract. For a portability boundary, prefer ANSI CL, ASDF/UIOP, Bordeaux Threads, CFFI, or Closer to MOP when those libraries fit the project's dependencies.

[SBCL User Manual](https://www.sbcl.org/manual/)
