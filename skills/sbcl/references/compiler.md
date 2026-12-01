# Compiler

## Compile functions and files

```lisp
(let ((fn (compile nil '(lambda (x) (1+ x)))))
  (assert (= (funcall fn 2) 3))
  (disassemble fn))
```

`compile` accepts a function name for a global definition or NIL with an explicit definition for an anonymous function. `compile` returns the function or name, a warnings indicator, and a failure indicator. `compile-file` returns the output pathname, a warnings indicator, and a failure indicator. Check the latter before loading, and retain diagnostics.

```lisp
(multiple-value-bind (fasl warnings-p failure-p)
    (compile-file "kernel.lisp")
  (when warnings-p (format *error-output* "~&Compiler diagnostics emitted.~%"))
  (when (or failure-p (null fasl))
    (error "Compilation failed"))
  (load fasl))
```

For a system, declare ASDF dependencies and compile or load through ASDF to preserve component order and compile-time availability. Use `eval-when (:compile-toplevel :load-toplevel :execute)` for helpers genuinely needed in all three contexts, such as a macro expander helper. FASLs are tied to implementation and build compatibility. Build and load them with compatible SBCL runtimes.

## Manage policy

| Quality | Controls |
| --- | --- |
| `speed` | Runtime performance |
| `safety` | Runtime checks and trust in assertions |
| `debug` | Debug information, local variable and frame visibility |
| `space` | Space trade-offs, including code size |
| `compilation-speed` | Compilation cost |
| `sb-ext:inhibit-warnings` | SBCL diagnostic verbosity, including optimization notes |

Qualities range from 0 to 3. Relative priorities drive compiler decisions. A function-local declaration or `locally` narrows scope. A top-level `declaim` or evaluated `proclaim` changes the compilation environment and needs deliberate management in a shared image. Establish build-wide policy in a reproducible build driver or use explicit local declarations. Recompile affected files and callers when changing policy, inlining, or global type declarations. Run debug and release builds in fresh processes to avoid stale FASLs and policy leakage. Use `sb-ext:describe-compiler-policy` for the current global settings and `sb-ext:restrict-compiler-policy` for process-wide bounds where appropriate.

```lisp
(defun sum-bytes (bytes)
  (declare (type (simple-array (unsigned-byte 8) (*)) bytes)
           (optimize (speed 3) (safety 2) (debug 1)))
  (loop for byte across bytes sum byte))

(assert (= 6 (sum-bytes (make-array 3 :element-type '(unsigned-byte 8)
                                      :initial-contents '(1 2 3)))))
(disassemble 'sum-bytes)
```

Start with checked public entry points and local declarations on measured kernels. A type declaration is an assertion about the supplied values. Prove accumulator bounds and representation invariants before adding narrow declarations or reducing safety. Verify edge cases under the intended release policy.

## Interpret disassembly

Compare the same compiled function under two policies or compare the actual compiled callers when inlining matters. Inspect compiler notes first, then look for generic arithmetic calls, boxing, allocation, bounds checks, foreign calls, and loop shape. Use a named function with runtime arguments to avoid mistaking constant folding for a fast general implementation. Instruction selection, annotations and call stubs depend on architecture and version. Confirm the effect with a benchmark.

[SBCL User Manual](https://www.sbcl.org/manual/)
