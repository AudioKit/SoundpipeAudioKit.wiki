# Types

  - [DryWetDualMixer](./DryWetDualMixer):
    Mix between two signals, usually used for a dry signal and wet signal
    Allows for independent control of dry and wet signal
  - [DryWetMixer](./DryWetMixer):
    Balanceable Mix between two signals, usually used for a dry signal and wet signal
  - [AmplitudeEnvelope](./AmplitudeEnvelope):
    Triggerable classic ADSR envelope
  - [AutoPanner](./AutoPanner):
    Table-lookup panning with linear interpolation
  - [AutoWah](./AutoWah):
    An automatic wah effect, ported from Guitarix via Faust.
  - [Balancer](./Balancer):
    This node outputs a version of the audio source, amplitude-modified so
    that its rms power is equal to that of the comparator audio source. Thus a
    signal that has suffered loss of power (eg., in passing through a filter
    bank) can be restored by matching it with, for instance, its own source. It
    should be noted that this modifies amplitude only; output signal is not
    altered in any other respect.
  - [BandPassButterworthFilter](./BandPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [BandRejectButterworthFilter](./BandRejectButterworthFilter):
    These filters are Butterworth second-order IIR filters.
    They offer an almost flat passband and very good precision and stopband attenuation.
  - [BitCrusher](./BitCrusher):
    This will digitally degrade a signal.
  - [ChowningReverb](./ChowningReverb):
    This is was built using the JC reverb implementation found in FAUST.
    According to the source code, the specifications for this implementation were
    found on an old SAIL DART backup tape.
  - [Clipper](./Clipper):
    Clips a signal to a predefined limit, in a "soft" manner, using one of three methods.
  - [CombFilterReverb](./CombFilterReverb):
    This filter reiterates input with an echo density determined by loopDuration.
    The attenuation rate is independent and is determined by reverbDuration, the
    reverberation duration (defined as the time in seconds for a signal to decay to 1/1000,
    or 60dB down from its original amplitude). Output from a comb filter will appear
    only after loopDuration seconds.
  - [Convolution](./Convolution):
    This module will perform partitioned convolution on an input signal using an
    ftable as an impulse response.
  - [CostelloReverb](./CostelloReverb):
    8 delay line stereo FDN reverb, with feedback matrix based upon physical
    modeling scattering junction of 8 lossless waveguides of equal characteristic impedance.
  - [DCBlock](./DCBlock):
    Implements the DC blocking filter Y\[i\] = X\[i\] - X\[i-1\] + (igain \* Y\[i-1\])  
    Based on work by Perry Cook.
  - [DynamicRangeCompressor](./DynamicRangeCompressor):
    Dynamic range compressor from Faust
  - [EqualizerFilter](./EqualizerFilter):
    A 2nd order tunable equalization filter that provides a
    peak/notch filter for building parametric/graphic equalizers.
    With gain above 1, there will be a peak at the center frequency
    with a width dependent on bandwidth. If gain is less than 1, a notch is
    formed around the center frequency.
  - [FlatFrequencyResponseReverb](./FlatFrequencyResponseReverb):
    This filter reiterates the input with an echo density determined by loop time. The attenuation rate is
    independent and is determined by the reverberation time (defined as the time in seconds for a signal to
    decay to 1/1000, or 60dB down from its original amplitude).  Output will begin to appear immediately.
  - [FormantFilter](./FormantFilter):
    When fed with a pulse train, it will generate a series of overlapping grains.
    Overlapping will occur when 1/freq \< dec, but there is no upper limit on the number of overlaps.
  - [HighPassButterworthFilter](./HighPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [HighShelfParametricEqualizerFilter](./HighShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [KorgLowPassFilter](./KorgLowPassFilter):
    Analogue model of the Korg 35 Lowpass Filter
  - [LowPassButterworthFilter](./LowPassButterworthFilter):
    These filters are Butterworth second-order IIR filters. They offer an almost flat
    passband and very good precision and stopband attenuation.
  - [LowShelfParametricEqualizerFilter](./LowShelfParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [ModalResonanceFilter](./ModalResonanceFilter):
    A modal resonance filter used for modal synthesis. Plucked and bell sounds can be created
    using  passing an impulse through a combination of modal filters.
  - [MoogLadder](./MoogLadder):
    Moog Ladder is an new digital implementation of the Moog ladder filter
    based on the work of Antti Huovilainen, described in the paper
    "Non-Linear Digital Implementation of the Moog Ladder Filter" (Proceedings of DaFX04, Univ of Napoli).
    This implementation is probably a more accurate digital representation of the original analogue filter.
  - [Panner](./Panner):
    Stereo Panner
  - [PeakingParametricEqualizerFilter](./PeakingParametricEqualizerFilter):
    This is an implementation of Zoelzer's parametric equalizer filter.
  - [Phaser](./Phaser):
    This is a stereo phaser, generated from Faust code taken from the Guitarix project.
  - [PitchShifter](./PitchShifter):
    Faust-based pitch shfiter
  - [ResonantFilter](./ResonantFilter):
    The output for reson appears to be very hot, so take caution when using this module.
  - [RolandTB303Filter](./RolandTB303Filter):
    Emulation of the Roland TB-303 filter
  - [StringResonator](./StringResonator):
    AKStringResonator passes the input through a network composed of comb,
    low-pass and all-pass filters, similar to the one used in some versions of the
    Karplus-Strong algorithm, creating a string resonator effect. The fundamental frequency
    of the “string” is controlled by the fundamentalFrequency.  
    This operation can be used to simulate sympathetic resonances to an input signal.
  - [TanhDistortion](./TanhDistortion):
    Distortion using a modified hyperbolic tangent function.
  - [ThreePoleLowpassFilter](./ThreePoleLowpassFilter):
    3-pole (18 db/oct slope) Low-Pass filter with resonance and tanh distortion.
  - [ToneComplementFilter](./ToneComplementFilter):
    A complement to the AKLowPassFilter.
  - [ToneFilter](./ToneFilter):
    A first-order recursive low-pass filter with variable frequency response.
  - [Tremolo](./Tremolo):
    Table-lookup tremolo with linear interpolation
  - [VariableDelay](./VariableDelay):
    A delay line with cubic interpolation.
  - [ZitaReverb](./ZitaReverb):
    8 FDN stereo zitareverb algorithm, imported from Faust.
  - [BrownianNoise](./BrownianNoise):
    Brownian noise generator
  - [Drip](./Drip):
    Physical model of the sound of dripping water.
    When triggered, it will produce a droplet of water.
  - [DynamicOscillator](./DynamicOscillator):
    Reads from the table sequentially and repeatedly at given frequency.
    Linear interpolation is applied for table look up from internal phase values.
  - [FMOscillator](./FMOscillator):
    Classic FM Synthesis audio generation.
  - [MetalBar](./MetalBar):
    Physical model approximating the sound of a struck metal bar
  - [MorphingOscillator](./MorphingOscillator):
    This is an oscillator with linear interpolation that is capable of morphing
    between an arbitrary number of wavetables.
  - [Oscillator](./Oscillator):
    Reads from the table sequentially and repeatedly at given frequency.
    Linear interpolation is applied for table look up from internal phase values.
  - [PWMOscillator](./PWMOscillator):
    Casio-style phase distortion with "pivot point" on the X axis This module is
    designed to emulate the classic phase distortion synthesis technique. From
    the mid 90's. The technique reads the first and second halves of the ftbl at
    different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [PhaseDistortionOscillator](./PhaseDistortionOscillator):
    Casio-style phase distortion with "pivot point" on the X axis
    This module is designed to emulate the classic phase distortion synthesis technique.
    From the mid 90's. The technique reads the first and second halves of the ftbl
    at different rates in order to warp the waveform. For example, pdhalf can
    smoothly transition a sinewave into something approximating a sawtooth wave.
  - [PhaseLockedVocoder](./PhaseLockedVocoder):
    This is a phase locked vocoder. It has the ability to play back an audio
    file loaded into an ftable like a sampler would. Unlike a typical sampler,
    mincer allows time and pitch to be controlled separately.
  - [PinkNoise](./PinkNoise):
    Faust-based pink noise generator
  - [PluckedString](./PluckedString):
    Karplus-Strong plucked string instrument.
  - [VocalTract](./VocalTract):
    Based on the Pink Trombone algorithm by Neil Thapen, this implements a physical
    model of the vocal tract glottal pulse wave. The tract model is based on the
    classic Kelly-Lochbaum
    segmented cylindrical 1d waveguide model, and the glottal pulse wave is a
    LF glottal pulse model.
  - [WhiteNoise](./WhiteNoise):
    White noise generator
  - [PitchTap](./PitchTap):
    Tap to do pitch tracking on any node.
    start() will add the tap, and stop() will remove it.
