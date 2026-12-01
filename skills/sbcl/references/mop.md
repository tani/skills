# SBCL Metaobject Protocol

- [Metaobject families](#metaobject-families)
- [Inspect classes and dispatch](#inspect-classes-and-dispatch)
- [Define a metaclass](#define-a-metaclass)
- [Extend slot definitions and access](#extend-slot-definitions-and-access)
- [Extend generic functions and methods](#extend-generic-functions-and-methods)
- [Validate protocol changes](#validate-protocol-changes)

## Metaobject families

| Family | Inspect | Extend |
| --- | --- | --- |
| Classes | `class-name`, `class-direct-superclasses`, `class-direct-subclasses`, `class-precedence-list`, `class-finalized-p`, `class-direct-default-initargs`, `class-default-initargs` | `ensure-class`, `ensure-class-using-class`, `validate-superclass`, `finalize-inheritance`, `compute-class-precedence-list`, `compute-default-initargs` |
| Slots | `class-direct-slots`, `class-slots`, `slot-definition-name`, `slot-definition-initargs`, `slot-definition-initform`, `slot-definition-initfunction`, `slot-definition-type`, `slot-definition-allocation`, `slot-definition-readers`, `slot-definition-writers`, `slot-definition-location` | `direct-slot-definition-class`, `effective-slot-definition-class`, `compute-slots`, `compute-effective-slot-definition`, slot access using-class hooks |
| Generic functions | `generic-function-name`, `generic-function-lambda-list`, `generic-function-methods`, `generic-function-method-class`, `generic-function-method-combination`, `generic-function-argument-precedence-order`, `generic-function-declarations` | `ensure-generic-function-using-class`, `compute-applicable-methods-using-classes`, `compute-effective-method`, `compute-discriminating-function` |
| Methods | `method-qualifiers`, `method-generic-function`, `method-lambda-list`, `method-specializers`, `method-function`, `accessor-method-slot-definition` | `make-method-lambda`, `add-method`, `remove-method` |
| Specializers | `eql-specializer-object`, `specializer-direct-methods`, `specializer-direct-generic-functions` | `intern-eql-specializer`; `add-direct-method`, `remove-direct-method` for maintaining backreferences |
| Callable instances | `funcallable-standard-object`, `funcallable-standard-class`, `funcallable-standard-instance-access` | `set-funcallable-instance-function` |

Use ANSI CL symbols where standardized and `sb-mop:` for the MOP additions. Use the [MOP dictionary](https://www.lispworks.com/documentation/lw81/MOP/mop/dictionary.html) for individual signatures, result types and restrictions. Confirm which interfaces SBCL exports and document any SBCL-specific requirement. Use Closer to MOP if adapting the protocol across implementations.

## Inspect classes and dispatch

```lisp
(defun effective-slot-summary (class-name)
  (let ((class (find-class class-name)))
    (unless (sb-mop:class-finalized-p class)
      (sb-mop:finalize-inheritance class))
    (loop for slot in (sb-mop:class-slots class)
          collect (list (sb-mop:slot-definition-name slot)
                        (sb-mop:slot-definition-allocation slot)
                        (sb-mop:slot-definition-initargs slot)))))

(defun applicable-method-summary (function-name &rest arguments)
  (loop for method in (compute-applicable-methods
                       (fdefinition function-name) arguments)
        collect (list (method-qualifiers method)
                      (mapcar (lambda (specializer)
                                (etypecase specializer
                                  (class (class-name specializer))
                                  (sb-mop:eql-specializer
                                   (list 'eql (sb-mop:eql-specializer-object
                                               specializer)))))
                              (sb-mop:method-specializers method)))))
```

Direct slots describe declarations on one class. Effective slots describe the merged layout of a finalized class. Readers and writers belong to direct slot definitions, and locations belong to effective definitions. Consult the relevant contract before interpreting a location, especially for shared slots. A class can be forward-referenced while superclass definitions are loading. Defer layout queries until the hierarchy can be finalized. Treat returned lists and metaobject state as implementation-owned.

## Define a metaclass

```lisp
(defclass schema-class (standard-class) ())

(defmethod sb-mop:validate-superclass ((class schema-class)
                                       (superclass standard-class))
  t)
```

Specialize superclass validation in the direction actually required. Explicitly decide whether instances of other metaclasses may serve as superclasses and whether a plain standard class may subclass a custom-metaclass class. Use `defclass` or `sb-mop:ensure-class` with canonicalized direct-slot data and superclass designators for supported class creation or redefinition. Preserve normal finalization and invalidation by delegating to standard methods. Recompute derived metadata each time its inputs change.

## Extend slot definitions and access

The following example records a custom slot option. The first direct slot definition that supplies a non-NIL tag wins.

```lisp
(defclass tagged-direct-slot (sb-mop:standard-direct-slot-definition)
  ((tag :initarg :tag :initform nil :reader slot-tag)))

(defclass tagged-effective-slot (sb-mop:standard-effective-slot-definition)
  ((tag :initform nil :accessor effective-slot-tag)))

(defmethod sb-mop:direct-slot-definition-class ((class schema-class) &rest initargs)
  (declare (ignore initargs))
  (find-class 'tagged-direct-slot))

(defmethod sb-mop:effective-slot-definition-class ((class schema-class) &rest initargs)
  (declare (ignore initargs))
  (find-class 'tagged-effective-slot))

(defmethod sb-mop:compute-effective-slot-definition
    ((class schema-class) name direct-slots)
  (declare (ignore name))
  (let ((slot (call-next-method)))
    (setf (effective-slot-tag slot)
          (some (lambda (direct)
                  (when (typep direct 'tagged-direct-slot)
                    (slot-tag direct)))
                direct-slots))
    slot))

(defclass schema-record ()
  ((payload :initarg :payload :accessor schema-payload :tag :serialized))
  (:metaclass schema-class))

(let* ((record (make-instance 'schema-record :payload 42))
       (slot (find 'payload (sb-mop:class-slots (class-of record))
                   :key #'sb-mop:slot-definition-name)))
  (assert (= 42 (schema-payload record)))
  (assert (eq :serialized (effective-slot-tag slot))))
```

Use `slot-value-using-class`, `(setf slot-value-using-class)`, `slot-boundp-using-class`, and `slot-makunbound-using-class` for custom storage or access. Specialize on the custom class and effective slot metaobject. Preserve the unbound state, missing-slot behavior and shared-allocation semantics, or define and test an explicit replacement protocol. Within an access method use `call-next-method` for normal storage to avoid recursively accessing the same slot through `slot-value`. Test both direct slot access and compiled generated accessors under the supported SBCL configurations. Restrict raw `standard-instance-access` to code with a valid location and layout invariants. Never cache locations across class redefinition without invalidation.

## Extend generic functions and methods

```lisp
(defclass domain-generic-function (standard-generic-function) ()
  (:metaclass sb-mop:funcallable-standard-class))

(defclass domain-method (standard-method) ())

(defgeneric domain-value (object)
  (:generic-function-class domain-generic-function)
  (:method-class domain-method))

(defmethod domain-value ((object integer)) (1+ object))
(assert (= 3 (domain-value 2)))
(assert (typep (first (sb-mop:generic-function-methods #'domain-value))
               'domain-method))
```

- Prefer method combination for rearranging otherwise ordinary method calls. Use `compute-effective-method` when modifying effective method construction, and `make-method-lambda` when changing method compilation. The latter runs while expanding a method definition, so arrange for its support and custom metaobjects to be available at compile time.
- Use `compute-applicable-methods-using-classes` only where class information determines applicability. Its second return value indicates whether the first result is definitive for those classes. EQL specializers can require actual argument values and therefore a fallback to `compute-applicable-methods`.
- Specialize `compute-discriminating-function` only for a new dispatch protocol. Keep method addition and removal, generic-function reinitialization and class evolution compatible with dispatch invalidation. Preserve the standard behavior via delegation where possible.
- Treat `method-function` as a protocol function with a MOP calling convention. Call the generic function for normal execution, including effective method combination and next methods. Prefer standard specializers unless the target implementation explicitly supports custom applicability semantics.

## Validate protocol changes

Exercise inherited and overridden metadata, mixed-metaclass hierarchies, shared and unbound slots, construction and reinitialization, compiled readers and writers, method addition and removal, EQL dispatch, class redefinition, and loading a FASL into a fresh image. Use a small isolated hierarchy to detect recursive protocol calls. Compare normal behavior before and after installing the custom protocol.

[AMOP dictionary](https://www.lispworks.com/documentation/lw81/MOP/mop/dictionary.html) · [SBCL User Manual](https://www.sbcl.org/manual/)
