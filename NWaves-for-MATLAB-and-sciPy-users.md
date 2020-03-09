*To be continued...*

<table>
<tr>
<td> scipy.signal </td> <td> NWaves </td>
</tr>
<tr>
<td colspan="2">

#### LTI representations

</td>
</tr>

<tr>
<td> 

```Python
z, p, k = tf2zpk(num, den)
```
</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var z = tf.Zeros;
var p = tf.Poles;
var k = tf.Gain;
```

</td>
</tr>

<tr>
<td> 

```Python
sos = tf2sos(num, den)
```

</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var sos = DesignFilter.TfToSos(tf);
```

</td>
</tr>

<tr>
<td> 

```Python
A, B, C, D = tf2ss(num, den)
```

</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var ss = tf.StateSpace;
// then get ss.A, ss.B, ss.C, ss.D
```

</td>
</tr>

<tr>
<td> 

```Python
num, den = zpk2tf(z, p, k)
```

</td>
<td>

```C#
ComplexDiscreteSignal z, p; // fill real & imag parts
double k;

var tf = new TransferFunction(z, p, k);
var num = tf.Numerator;
var den = tf.Denominator;
```

</td>
</tr>

<tr>
<td> 

```Python
sos = zpk2sos(z, p, k)
```

</td>
<td>

```C#
var tf = new TransferFunction(z, p, k);
var sos = DesignFilter.TfToSos(tf);
```

</td>
</tr>

<tr>
<td> 

```Python
num, den = ss2tf(A, B, C, D)
```

</td>
<td>

```C#
var ss = new StateSpace { A=a, B=b, C=c, D=d };
var tf = new TransferFunction(ss);
var num = tf.Numerator;
var den = tf.Denominator;
```

</td>
</tr>

<tr>
<td> 

```Python
num, den = sos2tf(sos)
```

</td>
<td>

```C#
TransferFunction[] sos; // fill array
var tf = DesignFilter.SosToTf(sos);
var num = tf.Numerator;
var den = tf.Denominator;
```

</td>
</tr>

<tr>
<td colspan="2">

#### Filtering

</td>
</tr>

<tr>
<td> 

```Python
y = scipy.signal.filtfilt(num, den, x)
```
</td>
<td>

```C#
var filter = new ZiFilter(num, den);
var y = filter.ZeroPhase(x);
```

</td>

<tr>
<td> 

```Python
y = scipy.signal.filtfilt(num, den, x)
```
</td>
<td>

```C#
var filter = new ZiFilter(num, den);
var y = filter.ZeroPhase(x);
```

</td>
</tr>

<tr>
<td> 

```Python
y = scipy.signal.sosfilt(sos, x)
```

</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var sos = DesignFilter.TfToSos(tf);
var filter = new FilterChain(sos);
var y = filter.ApplyTo(x);
```

</td>
</tr>

</table>



