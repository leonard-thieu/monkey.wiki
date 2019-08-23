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

<h4 id="Attributes"></h4>

#### <code>Method Attributes : [Int](Type-Int) ()</code>

Get class attributes.

<h4 id="ElementType"></h4>

#### <code>Method ElementType : [ClassInfo](Class-reflection.ClassInfo) ()</code>

Get array element type.

<h4 id="Interfaces"></h4>

#### <code>Method Interfaces : ClassInfo[] ()</code>

Get interfaces implemented by this class, or interfaces extended by this interface.

<h4 id="Name"></h4>

#### <code>Method Name : [String](Class-monkey.lang.String) ()</code>

Get name of class.

<h4 id="SuperClass"></h4>

#### <code>Method SuperClass : [ClassInfo](Class-reflection.ClassInfo) ()</code>

Get super class of class.

## Method Documentation

<h4 id="ArrayLength"></h4>

#### <code>Method ArrayLength : [Int](Type-Int) ( inst:[Object](Class-monkey.lang.Object) )</code>

Get length of an array.

<h4 id="ExtendsClass"></h4>

#### <code>Method ExtendsClass : [Bool](Type-Bool) ( clas:[ClassInfo](Class-reflection.ClassInfo) )</code>

Check if class extends another class, or implements an interface.

<h4 id="GetConst"></h4>

#### <code>Method GetConst : [ConstInfo](Class-reflection.ConstInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>

Get a class const.

<h4 id="GetConstructor"></h4>

#### <code>Method GetConstructor : [FunctionInfo](Class-reflection.FunctionInfo) ( argTypes:[ClassInfo](Class-reflection.ClassInfo) )</code>

Get a class constructor.

<h4 id="GetConstructors"></h4>

#### <code>Method GetConstructors : FunctionInfo[] ()</code>

Get all constructors declared by class.

<h4 id="GetConsts"></h4>

#### <code>Method GetConsts : ConstInfo[] ( recursive:[Bool](Type-Bool) )</code>

Get all consts declared by class.

<h4 id="GetElement"></h4>

#### <code>Method GetElement : [Object](Class-monkey.lang.Object) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int) )</code>

Get an array element.

<h4 id="GetField"></h4>

#### <code>Method GetField : [FieldInfo](Class-reflection.FieldInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>

Get a class field.

<h4 id="GetFields"></h4>

#### <code>Method GetFields : FieldInfo[] ( recursive:[Bool](Type-Bool) )</code>

Get all fields declared by class.

<h4 id="GetFunction"></h4>

#### <code>Method GetFunction : [FunctionInfo](Class-reflection.FunctionInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>

Get a class function.

<h4 id="GetFunctions"></h4>

#### <code>Method GetFunctions : FunctionInfo[] ( recursive:[Bool](Type-Bool) )</code>

Get all functions declared by class.

<h4 id="GetGlobal"></h4>

#### <code>Method GetGlobal : [GlobalInfo](Class-reflection.GlobalInfo) ( name:[String](Class-monkey.lang.String), recursive:[Bool](Type-Bool) )</code>

Get a class global.

<h4 id="GetGlobals"></h4>

#### <code>Method GetGlobals : GlobalInfo[] ( recursive:[Bool](Type-Bool) )</code>

Get all globals declared by class.

<h4 id="GetMethod"></h4>

#### <code>Method GetMethod : [MethodInfo](Class-reflection.MethodInfo) ( name:[String](Class-monkey.lang.String), argTypes:[ClassInfo](Class-reflection.ClassInfo), recursive:[Bool](Type-Bool) )</code>

Get a class method.

<h4 id="GetMethods"></h4>

#### <code>Method GetMethods : MethodInfo[] ( recursive:[Bool](Type-Bool) )</code>

Get all methods declared by class.

<h4 id="NewArray"></h4>

#### <code>Method NewArray : [Object](Class-monkey.lang.Object) ( length:[Int](Type-Int) )</code>

Create a new array box object of this class.

<h4 id="NewInstance"></h4>

#### <code>Method NewInstance : [Object](Class-monkey.lang.Object) ()</code>

Create a new object of this class.

<h4 id="SetElement"></h4>

#### <code>Method SetElement : [Void](Return-type-Void) ( inst:[Object](Class-monkey.lang.Object), index:[Int](Type-Int), value:[Object](Class-monkey.lang.Object) )</code>

Set an array element.
