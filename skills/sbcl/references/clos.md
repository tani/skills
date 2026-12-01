# Common Lisp Object System

- [Classes and slots](#classes-and-slots)
- [Initialization and evolution](#initialization-and-evolution)
- [Generic functions and dispatch](#generic-functions-and-dispatch)
- [Method combination](#method-combination)
- [Protocol debugging](#protocol-debugging)

## Classes and slots

```lisp
(defclass entity ()
  ((id :initarg :id :reader entity-id)
   (kind :allocation :class :initform :entity :reader entity-kind)))

(defclass account (entity)
  ((balance :initarg :balance :initform 0 :accessor balance-of :type integer))
  (:default-initargs :id (gensym "ACCOUNT-")))

(let ((account (make-instance 'account :balance 10)))
  (incf (balance-of account) 2)
  (assert (= 12 (balance-of account))))
```

- Use `:initarg` for the construction interface, `:initform` for slot defaults, and `:default-initargs` to supply initargs omitted by callers. Explicit initargs have priority. An instance slot without an initialization remains unbound and differs from a slot containing NIL.
- Use `:reader`, `:writer`, or `:accessor` for named generic access. Use `slot-value`, `slot-boundp`, `slot-makunbound`, and `slot-exists-p` for reflective access. `slot-unbound` and `slot-missing` are distinct extension hooks. A slot type declaration may be used by the implementation as an assertion. Validate external input explicitly.
- A class-allocated slot is shared by instances that inherit that same allocation. Redefining a same-named slot in a subclass can change allocation or which class owns the shared storage. Use multiple inheritance for composable protocols and inspect the class precedence list when ordering matters. Same-named direct slot definitions contribute to a single effective slot according to the inheritance rules.
- Prefer `defstruct` for a fixed record with a generated constructor and accessors when class evolution and CLOS instance initialization are unnecessary. Structure classes can still serve as method specializers.

## Initialization and evolution

| Operation | Protocol |
| --- | --- |
| `make-instance` | Resolve class, merge and validate initargs, allocate, then call `initialize-instance`. |
| `initialize-instance` | Default primary calls `shared-initialize` with T. Use an `:after` method for validation that needs initialized slots. |
| `shared-initialize` | Receives an instance and T, NIL or a list of slot names. Explicit initargs initialize matching slots. Selected unbound slots may receive their initforms. |
| `reinitialize-instance` | Apply new initargs to an existing instance. The default primary calls `shared-initialize` with NIL. |
| Class redefinition | Standard instances update lazily. `update-instance-for-redefined-class` receives added and discarded slot names and a plist of values of discarded bound local slots. |
| `change-class` | Change a standard instance's class in place. `update-instance-for-different-class` receives a previous-state instance and the current instance. |

```lisp
(defmethod initialize-instance :after ((object account) &key)
  (check-type (balance-of object) (integer 0 *)))
```

Use `shared-initialize` methods for defaults or invariants that truly apply to multiple lifecycle paths and make method lambda lists congruent. Validate migrations by creating instances before redefinition and exercising ordinary access afterward. For renames, copy a value from the discarded-slot plist when present, preserving a stored NIL. With `change-class`, read previous state during the update method and avoid retaining the temporary previous-state instance.

A migration can run when an older instance is first accessed after a class redefinition. Define the hook before replacing the class definition:

```lisp
(defclass user-profile () ((nickname :initarg :nickname)))
(defparameter *old-profile* (make-instance 'user-profile :nickname "Ada"))

(defmethod update-instance-for-redefined-class :after
    ((object user-profile) added discarded old-values &rest initargs)
  (declare (ignore discarded initargs))
  (when (member 'display-name added)
    (loop for (key value) on old-values by #'cddr
          when (eq key 'nickname)
            do (setf (slot-value object 'display-name) value))))

(defclass user-profile () ((display-name :reader display-name)))
(assert (string= "Ada" (display-name *old-profile*)))
```

## Generic functions and dispatch

```lisp
(defgeneric transfer (source target amount)
  (:argument-precedence-order source target amount)
  (:documentation "Move AMOUNT from SOURCE to TARGET."))

(defmethod transfer ((source account) (target account) (amount integer))
  (check-type amount (integer 0 *))
  (assert (<= amount (balance-of source)))
  (decf (balance-of source) amount)
  (incf (balance-of target) amount))

(defgeneric describe-unit (object unit)
  (:method ((object account) (unit (eql :cents)))
    (balance-of object)))
```

Only required parameters specialize. Use class specializers for class membership, `(eql form)` for object identity according to EQL, and T for the default specializer. Use wrappers or explicit predicates for arbitrary value ranges. All methods must have congruent lambda lists with the generic function. Dispatch compares specializers in argument precedence order, left to right by default. At a parameter an applicable EQL specializer precedes class specializers, and the argument's class precedence list ranks class specializers. `find-method` plus `remove-method` removes an exact registered method. `no-applicable-method` and `no-next-method` handle their respective failure cases.

## Method combination

Standard combination runs the most-specific `:around` first. Each around method may invoke the next method or short-circuit. The remaining call runs `:before` methods most-specific first, then the most-specific primary, then `:after` methods least-specific first on normal return. Primary methods can delegate with `call-next-method`. Auxiliary before and after methods run automatically and their return values are ignored. Use `unwind-protect` in an around method for mandatory cleanup. Use `next-method-p` if delegation is optional. When supplying replacement arguments to `call-next-method`, preserve the ordered applicable method set.

```lisp
(defgeneric contributions (object)
  (:method-combination list))
(defmethod contributions list ((object entity)) :entity)
(defmethod contributions list ((object account)) :account)
(assert (equal '(:account :entity)
               (contributions (make-instance 'account))))
```

Use short-form `define-method-combination` with `:operator` for custom aggregations. Use long form when method groups, qualifier patterns, ordering, and explicit calls need to be controlled. Long-form bodies construct effective-method forms using `call-method` and optionally `make-method`. Test empty groups, ordering, and return values. Generic function options such as `:method-class` and `:generic-function-class` lead into the [MOP protocol](mop.md).

```lisp
(define-method-combination merge-fields ()
  ((primary () :required t :order :most-specific-last))
  `(append ,@(mapcar (lambda (method) `(call-method ,method)) primary)))

(defgeneric fields (object)
  (:method-combination merge-fields))
(defmethod fields ((object entity)) (list :id (entity-id object)))
(defmethod fields ((object account)) (list :balance (balance-of object)))
(assert (equal '(:id demo :balance 10)
               (fields (make-instance 'account :id 'demo :balance 10))))
```

## Protocol debugging

Use `compute-applicable-methods` on the generic function and actual arguments to check applicability. Inspect method qualifiers and specializers and confirm the applicable method order. Inspect the class precedence list and effective slots for inheritance problems. Reproduce with small instances and use ordinary calls to exercise the complete method combination. Benchmark the actual dispatch pattern, including warm and cold paths when class evolution matters.

[Common Lisp HyperSpec, Objects](https://www.lispworks.com/documentation/HyperSpec/Body/07_.htm)
