ClassInfo objects describe classes declared by your program and in modules.

## Properties

- <code>[Attributes](#Attributes) : [Int](Type-Int) ()</code>
- <code>[ElementType](#ElementType) : [ClassInfo](Class-reflection.ClassInfo) ()</code>
- <code>[Interfaces](#Interfaces) : ClassInfo[] ()</code>
- <code>[Name](#Name) : [String](Class-monkey.lang.String) ()</code>
- <code>[SuperClass](#SuperClass) : [ClassInfo](Class-reflection.ClassInfo) ()</code>

## Methods

- <code>[ArrayLength](#ArrayLength) : [Int](Type-Int) ( inst:[Object](Class-monkey.lang.Object) )</code>
- <code>[ExtendsClass](#ExtendsClass) : [Bool](Type-Bool) ( clas:[ClassInfo](Class-reflection.ClassInfo) )</code>
- <code>[GetConst](#GetConst) : [ConstInfo](Class-reflection.ConstInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
- <code>[GetConstructor](#GetConstructor) : [FunctionInfo](Class-reflection.FunctionInfo) ( argTypes:[ClassInfo](Class-reflection.ClassInfo) )</code>
- <code>[GetConstructors](#GetConstructors) : FunctionInfo[] ()</code>
- <code>[GetConsts](#GetConsts) : ConstInfo[] ( recursive:[Bool](Type-Bool) )</code>
- <code>[GetElement](#GetElement) : [Object](Class-monkey.lang.Object) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int) )</code>
- <code>[GetField](#GetField) : [FieldInfo](Class-reflection.FieldInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
- <code>[GetFields](#GetFields) : FieldInfo[] ( recursive:[Bool](Type-Bool) )</code>
- <code>[GetFunction](#GetFunction) : [FunctionInfo](Class-reflection.FunctionInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>
- <code>[GetFunctions](#GetFunctions) : FunctionInfo[] ( recursive:[Bool](Type-Bool) )</code>
- <code>[GetGlobal](#GetGlobal) : [GlobalInfo](Class-reflection.GlobalInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
- <code>[GetGlobals](#GetGlobals) : GlobalInfo[] ( recursive:[Bool](Type-Bool) )</code>
- <code>[GetMethod](#GetMethod) : [MethodInfo](Class-reflection.MethodInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>
- <code>[GetMethods](#GetMethods) : MethodInfo[] ( recursive:[Bool](Type-Bool) )</code>
- <code>[NewArray](#NewArray) : [Object](Class-monkey.lang.Object) ( length:[Int](Type-Int) )</code>
- <code>[NewInstance](#NewInstance) : [Object](Class-monkey.lang.Object) ()</code>
- <code>[SetElement](#SetElement) : [Void](Return-type-Void) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int), value:[Object](Class-monkey.lang.Object) )</code>

## Detailed Discussion

ClassInfo objects describe classes declared by your program and in modules.

The ArrayLength, GetElement, SetElement and NewArray methods are only valid if the class represents an array box class. You can determine whether a class is an array box class with the ElementType method. If ElementType returns non-null, then the class is an array box class.

The recursive parameter of the GetConst, GetGlobal, GetField, GetMethod and GetFunction methods indicates whether or not the entire class hierarchy should be searched, or only the current class.

The recursive parameter of the GetConsts, GetGlobals, GetFields, GetMethods and GetFunctions methods indicates whether or not all declarations spanning the entire class hierarchy should be returned, or only those declared within the current class.

## Property Documentation

<h3 id="Attributes">

<code>Method Attributes : [Int](Type-Int) ()</code>
</h3>

Get class attributes.

<h3 id="ElementType">

<code>Method ElementType : [ClassInfo](Class-reflection.ClassInfo) ()</code>
</h3>

Get array element type.

<h3 id="Interfaces">

<code>Method Interfaces : ClassInfo[] ()</code>
</h3>

Get interfaces implemented by this class, or interfaces extended by this interface.

<h3 id="Name">

<code>Method Name : [String](Class-monkey.lang.String) ()</code>
</h3>

Get name of class.

<h3 id="SuperClass">

<code>Method SuperClass : [ClassInfo](Class-reflection.ClassInfo) ()</code>
</h3>

Get super class of class.

## Method Documentation

<h3 id="ArrayLength">

<code>Method ArrayLength : [Int](Type-Int) ( inst:[Object](Class-monkey.lang.Object) )</code>
</h3>

Get length of an array.

<h3 id="ExtendsClass">

<code>Method ExtendsClass : [Bool](Type-Bool) ( clas:[ClassInfo](Class-reflection.ClassInfo) )</code>
</h3>

Check if class extends another class, or implements an interface.

<h3 id="GetConst">

<code>Method GetConst : [ConstInfo](Class-reflection.ConstInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
</h3>

Get a class const.

<h3 id="GetConstructor">

<code>Method GetConstructor : [FunctionInfo](Class-reflection.FunctionInfo) ( argTypes:[ClassInfo](Class-reflection.ClassInfo) )</code>
</h3>

Get a class constructor.

<h3 id="GetConstructors">

<code>Method GetConstructors : FunctionInfo[] ()</code>
</h3>

Get all constructors declared by class.

<h3 id="GetConsts">

<code>Method GetConsts : ConstInfo[] ( recursive:[Bool](Type-Bool) )</code>
</h3>

Get all consts declared by class.

<h3 id="GetElement">

<code>Method GetElement : [Object](Class-monkey.lang.Object) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int) )</code>
</h3>

Get an array element.

<h3 id="GetField">

<code>Method GetField : [FieldInfo](Class-reflection.FieldInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
</h3>

Get a class field.

<h3 id="GetFields">

<code>Method GetFields : FieldInfo[] ( recursive:[Bool](Type-Bool) )</code>
</h3>

Get all fields declared by class.

<h3 id="GetFunction">

<code>Method GetFunction : [FunctionInfo](Class-reflection.FunctionInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>
</h3>

Get a class function.

<h3 id="GetFunctions">

<code>Method GetFunctions : FunctionInfo[] ( recursive:[Bool](Type-Bool) )</code>
</h3>

Get all functions declared by class.

<h3 id="GetGlobal">

<code>Method GetGlobal : [GlobalInfo](Class-reflection.GlobalInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>
</h3>

Get a class global.

<h3 id="GetGlobals">

<code>Method GetGlobals : GlobalInfo[] ( recursive:[Bool](Type-Bool) )</code>
</h3>

Get all globals declared by class.

<h3 id="GetMethod">

<code>Method GetMethod : [MethodInfo](Class-reflection.MethodInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>
</h3>

Get a class method.

<h3 id="GetMethods">

<code>Method GetMethods : MethodInfo[] ( recursive:[Bool](Type-Bool) )</code>
</h3>

Get all methods declared by class.

<h3 id="NewArray">

<code>Method NewArray : [Object](Class-monkey.lang.Object) ( length:[Int](Type-Int) )</code>
</h3>

Create a new array box object of this class.

<h3 id="NewInstance">

<code>Method NewInstance : [Object](Class-monkey.lang.Object) ()</code>
</h3>

Create a new object of this class.

<h3 id="SetElement">

<code>Method SetElement : [Void](Return-type-Void) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int), value:[Object](Class-monkey.lang.Object) )</code>
</h3>

Set an array element.
