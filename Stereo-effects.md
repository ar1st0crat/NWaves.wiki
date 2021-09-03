All stereo effects inherit from abstract class ```StereoEffect```. Like ```AudioEffect```, this class inherits from ```WetDryMixer``` with properties ```Wet``` and ```Dry```. [Wet-dry mixing functionality is the same as described here](https://github.com/ar1st0crat/NWaves/wiki/Audioeffects).

In other aspects ```StereoEffect``` is different, since this is a special kind of audio processors that produce _**stereo**_ data (left channel data + right channel data) based on either one signal (mono) or two signals (stereo, left and right channels).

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

All stereo effects (except ```BinauralPanEffect```) also have ```Pan``` property, since, essentially, they do amplitude (volume) panning - apply different gain for samples in the left and the right channel depending on the ```Pan``` value (float value in range [-1, 1]).


### Basic pan effect

The simplest stereo effect is ```PanEffect```. It does amplitude panning depending on the ```Pan``` value and according to certain pan law (pan rule):

```C#
var panEffect = new PanEffect(0.6f, PanRule.Sin4_5Db);

// parameters can be tweaked anytime:

panEffect.Pan = -0.6f;                // change pan from 0.6 to -0.6
panEffect.PanRule = PanRule.Sin3Db;   // change pan rule

float left, right;

// online
//while (new sample is available)
{
    panEffect.Process(sample, out left, out right);
    // do smth. with left and right
}

```

Enum ```PanRule``` defines the constants for various well-known pan rules (pan laws) (linear, balanced, constant power, sin 3dB, 4.5dB and 6dB, squareRoot 3dB and 4.5dB).

### Stereo delay

```StereoDelayEffect``` is simply a convenient wrapper around two separate ```DelayEffect```s (for left and right channel):

```C#

var delayLeft = 0.075f;   // 75 ms delay in left channel
var delayRight = 0.12f;   // 120 ms delay in right channel
var feedbackLeft = 0.7f;  // feedback coeff for left channel
var feedbackRight = 0.5f; // feedback coeff for right channel

var stereoDelay = new StereoDelayEffect(0.6f, delayLeft, delayRight, feedbackLeft, feedbackRight);

// parameters can be tweaked anytime:

stereoDelay.Pan = -0.6f;         // change pan from 0.6 to -0.6
stereoDelay.DelayLeft = 0.18f;   // change delay from 75 ms to 180 ms

```

[See comments regarding the last two parameters in constructor](https://github.com/ar1st0crat/NWaves/wiki/Audioeffects#delay-effect)

### Ping-pong delay



### ITD-ILD

### Binaural audio

<img src="https://github.com/ar1st0crat/NWaves.Samples/blob/main/screenshots/stereo.png" width="600" />

### Sample projects

[NWaves.DemoStereo project](https://github.com/ar1st0crat/NWaves.Samples/tree/main/NWaves.DemoStereo)
