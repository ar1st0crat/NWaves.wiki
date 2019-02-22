(...under construction...)

1) [Feature extractors](#feature-extractors)
2) [Post-processing](#post-processing)
3) [Serialization](#serialization)
4) [Time-domain feature extractor](#time-domain-feature-extractor)
5) [Spectral feature extractor](#spectral-feature-extractor)
6) [Pitch](#pitch)
7) [MPEG-7 feature extractor](#mpeg-7-feature-extractor)
8) [MFCC/PNCC](#mfccpncc)
9) [LPC/LPCC](#lpclpcc)
10) [AMS](#ams)
11) [Creating your own feature extractor](#creating-your-own-feature-extractor)

### Feature extractors

All feature extractors are inherited from abstract class ```FeatureExtractor```. It's relatively complex, so first we'll consider only the most important part. The rest will be discussed in section [Creating your own feature extractor](#creating-your-own-feature-extractor).

Each feature extractor has method ```ComputeFrom()``` that takes ```float[]``` array or ```DiscreteSignal``` as input and optionally starting and ending positions for analysis. Extractors can and must be reused: create extractor object once and call ```ComputeFrom()``` method every time there's a new portion of data and new features should be calculated.

All feature extractors decompose signal or array of samples into sequence of frames with certain hop. So in constructor of any feature extractor at least (1) sampling rate, (2) number of coefficients, (3) frame duration and (4) hop duration (in seconds) must be specified.

Properties:

- ```abstract int FeatureCount```
- ```abstract List<string> FeatureDescriptions```
- ```virtual List<string> DeltaFeatureDescriptions```
- ```virtual List<string> DeltaDeltaFeatureDescriptions```
- ```double FrameDuration``` (in seconds)
- ```double HopDuration``` (in seconds)
- ```int FrameSize``` (in samples)
- ```int HopSize``` (in samples)
- ```int SamplingRate```

Methods:

- ```abstract List<FeatureVector> ComputeFrom()```
- ```virtual List<FeatureVector> ParallelComputeFrom()```
- ```virtual bool IsParallelizable()```

Example:

```C#
var mfccExtractor = new MfccExtractor(signal.SamplingRate, 13, 0.025, 0.01);
var mfccVectors = mfccExtractor.ComputeFrom(signal);

// let's say we have some samples from external source
// let's also ignore first 100 samples
var newVectors = mfccExtractor.ComputeFrom(samples, 100, samples.Length);
```

Feature extractors return vector of feature vectors (```List<FeatureVector>```). Each feature vector contains time position (in seconds) and array of features:

- ```double TimePosition```
- ```float[] Features```

Also, there is method ```featureVector.Statistics()``` returning Dictionary with keys:

```C#
var stats = featureVector.Statistics();

var min = stats["min"];
var max = stats["max"];
var avg = stats["mean"];
```

Feature extractors can be parallelizable, i.e. they can create their internal clones which will simultaneously process different parts of signal. In this case property ```IsParallelizable``` will return true. All available extractors in NWaves are parallelizable, except ```PnccExtractor```. For example, ```LPCExtractor```:

```C#
var lpcExtractor = new LpcExtractor(signal.SamplingRate, 16, 0.032, 0.015);
var lpcVectors = lpcExtractor.ParallelComputeFrom(signal);
```

### Post-processing

- Mean subtraction
- Variance normalization
- Adding deltas and delta-deltas to existing feature vector
- Joining features (merging feature vectors)
- Extracting the featuregram

```C#
FeaturePostProcessing.NormalizeMean(mfccVectors);
FeaturePostProcessing.NormalizeVariance(mfccVectors, bias: 0);

FeaturePostProcessing.AddDeltas(mfccs, includeDeltaDelta: false)

var totalVectors = FeaturePostProcessing.Join(mfccs, lpcs, lpccs);

IEnumerable<float[]> featureGram = mfccs.Featuregram();
```

### Serialization

```C#
var mfccs = new MfccExtractor(signal.SamplingRate, 13).ComputeFrom(signal);

using (var csvFile = new FileStream("mfccs.csv", FileMode.Create))
{
    var serializer = new CsvFeatureSerializer(mfccs);
    await serializer.SerializeAsync(csvFile);
}
```

### Time-domain feature extractor

```C#
var sr = signal.SamplingRate;
var tdExtractor = new TimeDomainFeaturesExtractor(sr, "all", frameDuration, hopDuration);

var tdVectors = tdExtractor.ComputeFrom(signal);
```

### Spectral feature extractor

```C#
var spectralExtractor = new SpectralFeaturesExtractor(sr, "centroid, flatness, c1+c2+c3", 0.032, 0.015);
var tdExtractor = new TimeDomainFeaturesExtractor(sr, "all", frameDuration, hopDuration);

var vectors = FeaturePostProcessing.Join(
                  tdExtractor.ParallelComputeFrom(signal), 
                  spectralExtractor.ParallelComputeFrom(signal));

// each vector will contain 1) all time-domain features (energy, rms, entropy, zcr)
//                          2) specified spectral features

```

### Pitch

### MPEG-7 feature extractor

### MFCC/PNCC

```C#
var sr = signal.SamplingRate;

var mfccExtractor = new MfccExtractor(sr, 13, filterbankSize: 24, preEmphasis: 0.95);
var mfccVectors = mfccExtractor.ParallelComputeFrom(signal);

/* equivalent to:

var mfccExtractor = new MfccExtractor(sr, 13, filterbankSize: 24);
var preEmphasis = new PreEmphasisFilter(0.95);
var mfccVectors = mfccExtractor.ParallelComputeFrom(preEmphasis.ApplyTo(signal));

*/

var pnccExtractor = new PnccExtractor(sr, 13);
var pnccVectors = pnccExtractor.ComputeFrom(signal, /*from*/1000, /*to*/10000 /*sample*/);
FeaturePostProcessing.NormalizeMean(pnccVectors);
```

### LPC/LPCC

### AMS

### Creating your own feature extractor