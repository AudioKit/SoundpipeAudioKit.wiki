# BrownianNoise

Brownian noise generator

``` swift
public class BrownianNoise: Node 
```

## Inheritance

`Node`

## Initializers

### `init(amplitude:)`

Initialize this brown-noise node

``` swift
public init(
        amplitude: AUValue = amplitudeDef.defaultValue
    ) 
```

#### Parameters

  - amplitude: Amplitude. (Value between 0-1).

## Properties

### `connections`

``` swift
public var connections: [Node] 
```

### `avAudioNode`

``` swift
public var avAudioNode 
```

### `amplitudeDef`

Specification details for amplitude

``` swift
public static let amplitudeDef 
```

### `amplitude`

Amplitude. (Value between 0-1).

``` swift
@Parameter(amplitudeDef) public var amplitude: AUValue
```
