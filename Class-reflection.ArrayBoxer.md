The ArrayBoxer class is a utility class that allows you to box and unbox arrays for use with reflection.

## Functions

- <code>[Box](#Box) : [Object](Class-monkey.lang.Object) ( value:T )</code>
- <code>[Unbox](#Unbox) : T[] ( box:[Object](Class-monkey.lang.Object) )</code>

## Detailed Discussion

The ArrayBoxer class is a utility class that allows you to box and unbox arrays for use with reflection.

Box objects can be passed to the SetValue methods of FieldInfo and GlobalInfo objects, and used as parameters for the Invoke methods of MethodInfo and FunctionInfo objects.

Box objects are also returned by the GetValue methods of ConstInfo, FieldInfo and GlobalInfo objects, and by the Invoke methods of MethodInfo and FunctionInfo objects.

## Function Documentation

<h4 id="Box"></h4>

#### <code>Function Box : [Object](Class-monkey.lang.Object) ( value:T )</code>

Box an array.

<h4 id="Unbox"></h4>

#### <code>Function Unbox : T[] ( box:[Object](Class-monkey.lang.Object) )</code>

Unbox an array.
