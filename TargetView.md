# TargetView

Class that controlls the targets for the Drag and Drop game

``` swift
public class TargetView: UIImageView 
```

## Inheritance

`UIImageView`

## Initializers

### `init(coder:)`

Init shouldnt be called and if it is diaplays the fatal error

``` swift
public required init(coder aDecoder: NSCoder) 
```

### `init(letter:sideLength:)`

This init function displays the empty tile that the user will drag the string into

``` swift
public init(letter: Character, sideLength: CGFloat) 
```

#### Parameters

  - Letter: \[in\] the string that will be dragged into it
  - sideLength: \[in\] the length of the tile

## Properties

### `letter`

``` swift
var letter: Character
```

### `isMatched`

``` swift
var isMatched: Bool = false
```
