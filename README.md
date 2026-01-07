# Gate
This is a VST3/AU compressor plugin made with [JUCE](https://juce.com/). The sole purpose of this plugin is to showcase and test the performance of my `Gate` class in [punk_dsp](https://github.com/gmoican/punk_dsp).

[![Gate](https://github.com/gmoican/Gate/actions/workflows/build.yml/badge.svg)](https://github.com/gmoican/Gate/actions/workflows/build.yml)

![DemoImage](docs/demo.png)

## Features

The `Gate` class uses the following logic for applying dynamic processing:
1. Identify sidechain.
2. Measure sidechain.
3. Compute gain reduction.
4. Apply gain reduction.

All classes have methods for updating the following parameters:
- Ratio.
- Threshold (in decibels).
- Knee (in decibels).
- Attack and release times (in miliseconds).
- Make-up gain (in decibels).
- Mix (in percentage).

Furthermore, there is a `getGainReduction` method meant to be used in the GUI for displaying the current gain reduction.

## Usage examples

```cpp
// --- PluginProcessor.h ---
#include "punk_dsp/punk_dsp.h"

class PluginProcessor : public juce::AudioProcessor
{
public:
    /* Your processor public stuff
     * ...
     */
private:
    /* Your processor private stuff
     * ...
     */
    punk_dsp::Gate gate;
};

// --- PluginProcessor.cpp ---
void PluginProcessor::prepareToPlay(double sampleRate, int samplesPerBlock)
{
    juce::dsp::ProcessSpec spec;
    spec.maximumBlockSize = samplesPerBlock;
    spec.numChannels = getTotalNumOutputChannels();
    spec.sampleRate = sampleRate;

    gate.prepare( spec );

    // Your code...
}

void PluginProcessor::updateParameters()
{
    // Examples
    gate.updateThres(-60.f);
    gate.updateRatio(6.f);
    gate.updateMix(90.f);

    // Your code...
}

void PunkOTTProcessor::processBlock (juce::AudioBuffer<float>& buffer)
{
    gate.process(buffer);
}
```

## Plugins that make use of this compressor
* [PunkOTT](https://github.com/gmoican/PunkOTT) and [PunkOTT-MB](https://github.com/gmoican/PunkOTT-MB), my take on OTT-style processors.

