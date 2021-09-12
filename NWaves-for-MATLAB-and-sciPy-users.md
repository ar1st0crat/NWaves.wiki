
<table>
<tr>
<td width="30%"> scipy.signal </td> <td> NWaves </td>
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
num, den = zpk2tf(z, p, k)
```

</td>
<td>

```C#
Complex[] z = new [] { ... }; // zeros
Complex[] p = new [] { ... }; // poles

var tf = new TransferFunction(z, p, k);
var num = tf.Numerator;
var den = tf.Denominator;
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
y = lfilter(num, den, x)
```
</td>
<td>

```C#
var filter = new IirFilter(num, den);
// or if den == [1]:
// var filter = new FirFilter(num);
var y = filter.ApplyTo(x);
```

</td>
</tr>

<tr>
<td> 

```Python
y = lfilter(num, den, x, zi=zi)
```
</td>
<td>

```C#
var filter = new ZiFilter(num, den);
filter.Init(zi);
var y = filter.ApplyTo(x);
```

</td>
</tr>

<tr>
<td> 

```Python
zi = lfilter_zi(num, den)
```
</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var zi = tf.Zi;
```

</td>
</tr>

<tr>
<td> 

```Python
p = 3*(max(len(num), len(den))-1)
y = filtfilt(num, den, x, padlen=p)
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
y = sosfilt(sos, x)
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

<tr>
<td colspan="2">

#### Filter design

</td>
</tr>

<tr>
<td> 

```Python
# cutoff freqs are in range [0..1]:
# fc = 2*f / fs

h1 = firwin(order, 0.2,
            window='blackman')
h2 = firwin(order, 0.2,
            pass_zero=False)
h3 = firwin(order, [0.2, 0.6])
h4 = firwin(order, [0.2, 0.6],
            pass_zero=False)
```

</td>
<td>

```C#
// cutoff freqs are in range [0, 0.5]:
// fc = f / fs

var h1 = DesignFilter.FirWinLp(order, 0.1);
var h2 = DesignFilter.FirWinHp(order, 0.1,
                      WindowType.Hamming);
var h3 = DesignFilter.FirWinBs(order, 0.1, 0.3,
                      WindowType.Hamming);
var h4 = DesignFilter.FirWinBp(order, 0.1, 0.3,
                      WindowType.Hamming);
```

</td>
</tr>

<tr>
<td> 

```Python
order = 19
freqs = [0, 0.25, 0.5, 0.54, 0.75, 1.0]
gain = [1, 1, 1, 0.9, 0, 0]
kernel = firwin2(order, freqs, gain)
```

</td>
<td>

```C#
var order = 19;
double[] freqs = { 0, 0.125, 0.25, 0.27, 0.375, 0.5 };
double[] gains = { 1, 1, 1, 0.9, 0, 0 };
var kernel = DesignFilter.Fir(order, freqs, gains,
                              WindowType.Hamming);
```

</td>
</tr>

<tr>
<td> 

```Python
order = 57
freqs = [ 0, 0.3, 0.34, 1 ]
gain = [ 1, 0 ]
weights = [ 0.01, 0.1 ]
kernel = remez(order, freqs, response, weights)
```

</td>
<td>

```C#
var order = 57;
double[] freqs = { 0, 0.15, 0.17, 0.5 };
double[] response = { 1, 0 };
double[] weights = { 0.01, 0.1 };

var remez = new Remez(order, freqs, response, weights);
var kernel = remez.Design();

// or in this particular case, also:
kernel = DesignFilter.FirEquirippleLp(57, 0.15, 0.17,
                                          0.01, 0.1);
```

</td>
</tr>

<tr>
<td> 

```Python
w, h = freqz(num, den, 1024)
```

</td>
<td>

```C#
var tf = new TransferFunction(num, den);
var h = tf.FrequencyResponse(1024).Magnitude;
```

</td>
</tr>

</table>



