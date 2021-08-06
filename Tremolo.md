# Tremolo

Table-lookup tremolo with linear interpolation

``` swift
public class Tremolo: DynamicWaveformNode 
```

## Inheritance

`DynamicWaveformNode`

## Initializers

### `init(_:frequency:depth:waveform:)`

Initialize this tremolo node

``` swift
public init(
        _ input: Node,
        frequency: AUValue = frequencyDef.defaultValue,
        depth: AUValue = depthDef.defaultValue,
        waveform: Table = Table(.positiveSine)
        ) 
```

#### Parameters

  - input: Input node to process
  - frequency: Frequency (Hz)
  - depth: Depth
  - waveform: Shape of the curve

## Properties

### `connections`

Connected nodes

``` swift
public var connections: [Node] 
```

### `avAudioNode`

Underlying AVAudioNode

``` swift
public var avAudioNode 
```

### `waveformUpdateHandler`

Callback when the wavetable is updated

``` swift
public var waveformUpdateHandler: ([Float]) -> Void 
```

### `frequencyDef`

Specification details for frequency

``` swift
public static let frequencyDef 
```

### `frequency`

Frequency (Hz)

``` swift
@Parameter(frequencyDef) public var frequency: AUValue
```

### `depthDef`

Specification details for depth

``` swift
public static let depthDef 
```

### `depth`

Depth

``` swift
@Parameter(depthDef) public var depth: AUValue
```

## Methods

### `setWaveform(_:)`

Sets the wavetable of the oscillator node

``` swift
public func setWaveform(_ waveform: Table) 
```

#### Parameters

  - waveform: The waveform of oscillation

### `getWaveformValues()`

Gets the floating point values stored in the oscillator's wavetable

``` swift
public func getWaveformValues() -> [Float] 
```

### `setWaveformUpdateHandler(_:)`

Set the waveform change handler

``` swift
public func setWaveformUpdateHandler(_ handler: @escaping ([Float]) -> Void) 
```

#### Parameters

  - handler: Closure with an array of floats as the argument
