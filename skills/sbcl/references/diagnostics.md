# Diagnostics

## Trace call flow

```lisp
(defun increment (x) (1+ x))
(trace increment)
(unwind-protect (assert (= (increment 2) 3))
  (untrace increment))
```

Use `(trace)` to list traced functions and `(untrace)` to remove all tracing. Bind `*trace-output*` to capture output. SBCL accepts per-function options such as `(trace increment :break t)` for interactive investigation. Set print limits if arguments contain large graphs. Avoid timing while tracing. Inlined calls and compiled local calls can bypass the global function binding. Recompile callers with a suitable `notinline` declaration for a controlled diagnosis, and check that the observed behavior still reproduces. Use `(trace generic-name :methods t)` to include methods, and use MOP inspection to identify methods selected for a concrete call.

## Sample the representative workload

Load the module as an earlier top-level form so the package exists when the reader encounters `sb-sprof:`.

```lisp
(require :sb-sprof)

(defun sample-cpu (limit)
  (loop for i below limit count (oddp (isqrt i))))

(sb-sprof:with-profiling (:mode :cpu :max-samples 2000 :report :flat)
  (sample-cpu 20000000))
(sb-sprof:report :type :graph)
```

- Use `:cpu` for CPU time, `:time` for elapsed-time sampling, and `:alloc` for allocation sampling where supported. Check platform and thread support in the target version. Use a sufficiently long run and inspect the number of samples. Allocation sample counts are estimates and differ from exact bytes.
- Read self samples to locate computation in a frame and cumulative samples or the call graph to find expensive call paths. Inlined code may be attributed to an enclosing function. Pooling worker samples can hide imbalance, so inspect thread selection when investigating parallel workloads.
- For a manually delimited run, use `sb-sprof:start-profiling`, stop with `sb-sprof:stop-profiling` in `unwind-protect`, and report afterward. Reset between independent runs or use the macro's reset policy explicitly.

## Count calls to selected functions

```lisp
(sb-profile:profile increment)
(unwind-protect
     (progn
       (sb-profile:reset)
       (dotimes (i 10000) (increment i))
       (sb-profile:report :limit 10))
  (sb-profile:unprofile increment))
```

Instrument a small set of named functions. The per-call wrappers can dominate tiny operations, and parallel allocation attribution can be inaccurate. Use `time` and deltas of `sb-ext:get-bytes-consed` in a separate warmed run. Keep unrelated allocations out of that run and record GC activity, input size, and repeat variability.

[SBCL User Manual](https://www.sbcl.org/manual/)
