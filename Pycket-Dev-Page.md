Ok there's not much here right now, but here are some random dev notes that might help:

# Random notes

    .interpret should only be called from interpret_one


# JIT notes

Get the trace log from the jit:

    PYPYLOG=jit-log-opt:logfile ./pycket-c a.rkt

# Playing with Racket data internally

## Structs

### How to create a struct object?

Get the struct type

    from pycket.prims.general import exn_fail

Now you can directly call the `constructor` with the arguments (as long as you have a continuation and environment in hand).

    exn_fail.constructor.call([message, marks], env, cont)

### How to access a field?

Just like the constructor, we can call it's `accessor` with the 
object and the field number.

    exn_fail.accessor.call([exn_object, 0], env, cont)

Careful about the field argument, it is also related to the parents offset, so it's really 0 + field.

## Paremeters

Internally get a value from a parameter : 

    port = current_error_param.get(cont)