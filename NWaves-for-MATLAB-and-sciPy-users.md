*To be continued...*

<table>
<tr>
<td> sciPy </td> <td> NWaves </td>
</tr>
<tr>
<td colspan="2">

#### Zero-phase filtering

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
</tr>

<tr>
<td colspan="2">

#### Second Order Sections

</td>
</tr>
<tr>
<td> 

```Python
sos = scipy.signal.tf2sos(num, den)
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



