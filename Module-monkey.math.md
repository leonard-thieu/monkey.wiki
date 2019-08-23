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

<h3 id="ACos">

<code>Function ACos : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc cosine of **x**, in degrees.

<h3 id="ACosr">

<code>Function ACosr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc cosine of **x**, in radians.

<h3 id="ASin">

<code>Function ASin : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc sine of **x**, in degrees.

<h3 id="ASinr">

<code>Function ASinr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc sine of **x**, in radians.

<h3 id="ATan">

<code>Function ATan : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc tangent of **x**, in degrees.

<h3 id="ATan2">

<code>Function ATan2 : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Returns the arc tangent of **x** / **y**, in degrees.

The function uses the signs of **x** and **y** to compute the correct quadrant for the result.

<h3 id="ATan2r">

<code>Function ATan2r : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Returns the arc tangent of **x** / **y**, in radians.

The function uses the signs of **x** and **y** to compute the correct quadrant for the result.

<h3 id="ATanr">

<code>Function ATanr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the arc tangent of **x**, in radians.

<h3 id="Abs">

<code>Function Abs : [Int](Type-Int) ( x:[Int](Type-Int) )</code>
</h3>

Returns the absolute value of **x**, that is, +@x if **x**>=0 and -@x if **x**<0.

<h3 id="Abs(2)">

<code>Function Abs : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the absolute value of **x**, that is, +@x if **x**>=0 and -@x if **x**<0.

<h3 id="Ceil">

<code>Function Ceil : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the smallest integral value that is not less than **x**.

<h3 id="Clamp">

<code>Function Clamp : [Int](Type-Int) ( x:[Int](Type-Int), min:[Int](Type-Int), max:[Int](Type-Int) )</code>
</h3>

Clamps **x** to the range **min** through **max** inclusive.

<h3 id="Clamp(2)">

<code>Function Clamp : [Float](Type-Float) ( x:[Float](Type-Float), min:[Float](Type-Float), max:[Float](Type-Float) )</code>
</h3>

Clamps **x** to the range **min** through **max** inclusive.

<h3 id="Cos">

<code>Function Cos : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the cosine of **x** degrees.

<h3 id="Cosr">

<code>Function Cosr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the cosine of **x** radians.

<h3 id="Exp">

<code>Function Exp : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the base-e exponential function of **x**, which is the **e** number raised to the power **x**.

<h3 id="Floor">

<code>Function Floor : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the largest integral value that is not greater than **x**.

<h3 id="Log">

<code>Function Log : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the natural logarithm of **x**.

<h3 id="Max">

<code>Function Max : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>
</h3>

Returns the maximum of **x** and **y**.

<h3 id="Max(2)">

<code>Function Max : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Returns the maximum of **x** and **y**.

<h3 id="Min">

<code>Function Min : [Int](Type-Int) ( x:[Int](Type-Int), y:[Int](Type-Int) )</code>
</h3>

Returns the minimum of **x** and **y**.

<h3 id="Min(2)">

<code>Function Min : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Returns the minimum of **x** and **y**.

<h3 id="Pow">

<code>Function Pow : [Float](Type-Float) ( x:[Float](Type-Float), y:[Float](Type-Float) )</code>
</h3>

Returns **x** raised to the power **y**.

<h3 id="Sgn">

<code>Function Sgn : [Int](Type-Int) ( x:[Int](Type-Int) )</code>
</h3>

Returns -1 if **x** is less than zero, +1 if **x** is greater than zero or 0 if **x** is equal to zero.

<h3 id="Sgn(2)">

<code>Function Sgn : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns -1 if **x** is less than zero, +1 if **x** is greater than zero or 0 if **x** is equal to zero.

<h3 id="Sin">

<code>Function Sin : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the sine of **x** degrees.

<h3 id="Sinr">

<code>Function Sinr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the sine of **x** radians.

<h3 id="Sqrt">

<code>Function Sqrt : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the square root of **x**.

<h3 id="Tan">

<code>Function Tan : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the tangent of **x** degrees.

<h3 id="Tanr">

<code>Function Tanr : [Float](Type-Float) ( x:[Float](Type-Float) )</code>
</h3>

Returns the tangent of **x** radians.
