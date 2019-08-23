The math module provides math related constants and functions.

## Constants

- `HALFPI : Float`
- `PI : Float`
- `TWOPI : Float`

## Functions

- <code>[ACos](#ACos) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[ACosr](#ACosr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[ASin](#ASin) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[ASinr](#ASinr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[ATan](#ATan) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[ATan2](#ATan2) : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[ATan2r](#ATan2r) : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[ATanr](#ATanr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Abs](#Abs) : [Int](Type-Int) ( x:[Int](Type-Int) )</code>
- <code>[Abs](#Abs(2)) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Ceil](#Ceil) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Clamp](#Clamp) : [Int](Type-Int) ( x:[Int](Type-Int), min:[Int](Type-Int), max:[Int](Type-Int) )</code>
- <code>[Clamp](#Clamp(2)) : [Float](Type-Float) ( x:[Float](Type-Float), min:[Float](Type-Float), max:[Float](Type-Float) )</code>
- <code>[Cos](#Cos) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Cosr](#Cosr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Exp](#Exp) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Floor](#Floor) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Log](#Log) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Max](#Max) : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>
- <code>[Max](#Max(2)) : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[Min](#Min) : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>
- <code>[Min](#Min(2)) : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[Pow](#Pow) : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
- <code>[Sgn](#Sgn) : [Int](Type-Int) ( x:[Int](Type-Int) )</code>
- <code>[Sgn](#Sgn(2)) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Sin](#Sin) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Sinr](#Sinr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Sqrt](#Sqrt) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Tan](#Tan) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
- <code>[Tanr](#Tanr) : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

## Detailed Discussion

The math module provides math related constants and functions.

## Function Documentation

<h4 id="ACos"></h4>

#### <code>Function ACos : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc cosine of **x**, in degrees.

<h4 id="ACosr"></h4>

#### <code>Function ACosr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc cosine of **x**, in radians.

<h4 id="ASin"></h4>

#### <code>Function ASin : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc sine of **x**, in degrees.

<h4 id="ASinr"></h4>

#### <code>Function ASinr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc sine of **x**, in radians.

<h4 id="ATan"></h4>

#### <code>Function ATan : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc tangent of **x**, in degrees.

<h4 id="ATan2"></h4>

#### <code>Function ATan2 : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

Returns the arc tangent of **x** / **y**, in degrees.

The function uses the signs of **x** and **y** to compute the correct quadrant for the result.

<h4 id="ATan2r"></h4>

#### <code>Function ATan2r : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

Returns the arc tangent of **x** / **y**, in radians.

The function uses the signs of **x** and **y** to compute the correct quadrant for the result.

<h4 id="ATanr"></h4>

#### <code>Function ATanr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the arc tangent of **x**, in radians.

<h4 id="Abs"></h4>

#### <code>Function Abs : [Int](Type-Int) ( x:[Int](Type-Int) )</code>

Returns the absolute value of **x**, that is, +@x if **x**>=0 and -@x if **x**<0.

<h4 id="Abs(2)"></h4>

#### <code>Function Abs : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the absolute value of **x**, that is, +@x if **x**>=0 and -@x if **x**<0.

<h4 id="Ceil"></h4>

#### <code>Function Ceil : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the smallest integral value that is not less than **x**.

<h4 id="Clamp"></h4>

#### <code>Function Clamp : [Int](Type-Int) ( x:[Int](Type-Int), min:[Int](Type-Int), max:[Int](Type-Int) )</code>

Clamps **x** to the range **min** through **max** inclusive.

<h4 id="Clamp(2)"></h4>

#### <code>Function Clamp : [Float](Type-Float) ( x:[Float](Type-Float), min:[Float](Type-Float), max:[Float](Type-Float) )</code>

Clamps **x** to the range **min** through **max** inclusive.

<h4 id="Cos"></h4>

#### <code>Function Cos : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the cosine of **x** degrees.

<h4 id="Cosr"></h4>

#### <code>Function Cosr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the cosine of **x** radians.

<h4 id="Exp"></h4>

#### <code>Function Exp : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the base-e exponential function of **x**, which is the **e** number raised to the power **x**.

<h4 id="Floor"></h4>

#### <code>Function Floor : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the largest integral value that is not greater than **x**.

<h4 id="Log"></h4>

#### <code>Function Log : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the natural logarithm of **x**.

<h4 id="Max"></h4>

#### <code>Function Max : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>

Returns the maximum of **x** and **y**.

<h4 id="Max(2)"></h4>

#### <code>Function Max : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

Returns the maximum of **x** and **y**.

<h4 id="Min"></h4>

#### <code>Function Min : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>

Returns the minimum of **x** and **y**.

<h4 id="Min(2)"></h4>

#### <code>Function Min : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

Returns the minimum of **x** and **y**.

<h4 id="Pow"></h4>

#### <code>Function Pow : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>

Returns **x** raised to the power **y**.

<h4 id="Sgn"></h4>

#### <code>Function Sgn : [Int](Type-Int) ( x:[Int](Type-Int) )</code>

Returns -1 if **x** is less than zero, +1 if **x** is greater than zero or 0 if **x** is equal to zero.

<h4 id="Sgn(2)"></h4>

#### <code>Function Sgn : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns -1 if **x** is less than zero, +1 if **x** is greater than zero or 0 if **x** is equal to zero.

<h4 id="Sin"></h4>

#### <code>Function Sin : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the sine of **x** degrees.

<h4 id="Sinr"></h4>

#### <code>Function Sinr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the sine of **x** radians.

<h4 id="Sqrt"></h4>

#### <code>Function Sqrt : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the square root of **x**.

<h4 id="Tan"></h4>

#### <code>Function Tan : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the tangent of **x** degrees.

<h4 id="Tanr"></h4>

#### <code>Function Tanr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>

Returns the tangent of **x** radians.
