All stereo effects are subclasses of abstract class ```StereoEffect```. Like ```AudioEffect```, this class inherits from ```WetDryMixer``` with properties ```Wet``` and ```Dry```. [Wet-dry mixing functionality is the same as described here](https://github.com/ar1st0crat/NWaves/wiki/Audioeffects).

In other aspects ```StereoEffect``` is different, since this is a special kind of audio processors that always produces _**stereo**_ data (left channel data + right channel data) based on either one signal (mono) or two signals (stereo, left and right channels).

Hence, the family of ```Process()``` and ```ApplyTo()``` methods have different prototypes:

```C#

// Process two channels : [ input left , input right ] -> [ output left , output right ]
void Process(ref float left, ref float right);

// Process mono channel : input sample -> [ output left , output right ]
void Process(float sample, out float left, out float right);

// Process two channels (in blocks) : [ input left , input right ] -> [ output left , output right ]
void Process(float[] inputLeft,
             float[] inputRight,
             float[] outputLeft,
             float[] outputRight,
             int count = 0,
             int inputPos = 0,
             int outputPos = 0);

// Process mono channel (in blocks) : [ input ] -> [ output left , output right ]
void Process(float[] input,
             float[] outputLeft,
             float[] outputRight,
             int count = 0,
             int inputPos = 0,
             int outputPos = 0);

// Offline processing : [ input signal ] -> [ output left signal , output right signal ]
(DiscreteSignal, DiscreteSignal) ApplyTo(DiscreteSignal signal);

// Offline processing : [ input left signal , input right signal ] -> [ output left signal , output right signal ]
(DiscreteSignal, DiscreteSignal) ApplyTo(DiscreteSignal left, DiscreteSignal right);

```

### Basic pan effect

### Stereo delay

### Ping-pong delay

### ITD-ILD

### Binaural audio

<img src="https://github.com/ar1st0crat/NWaves.Samples/blob/main/screenshots/stereo.png" width="600" />

### Sample projects

[NWaves.DemoStereo project](https://github.com/ar1st0crat/NWaves.Samples/tree/main/NWaves.DemoStereo)
