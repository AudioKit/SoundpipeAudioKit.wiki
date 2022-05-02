# DryWetDualMixer

Mix between two signals, usually used for a dry signal and wet signal
Allows for independent control of dry and wet signal

``` swift
public class DryWetDualMixer: Node 
```

## Inheritance

`Node`

## Initializers

### `init(_:_:dryAmount:wetAmount:)`

Initialize this dry wet mixer node

``` swift
public init(_ input1: Node,
                _ input2: Node,
                dryAmount: AUValue = dryDef.defaultValue,
                wetAmount: AUValue = wetDef.defaultValue) 
```

#### Parameters

  - input1: 1st source
  - input2: 2nd source
  - dryAmount: Amount of dry signal
  - wetAmount: Amount of wet signal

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

### `dryDef`

``` swift
public static let dryDef 
```

### `dry`

``` swift
@Parameter(dryDef) public var dry: AUValue
```

### `wetDef`

Specification details for wetds

``` swift
public static let wetDef 
```

### `wet`

``` swift
@Parameter(wetDef) public var wet: AUValue
```
