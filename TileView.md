# TileView

Class for the tile in the Drag and Drop game

``` swift
public class TileView: UIImageView 
```

## Inheritance

`UIImageView`

## Initializers

### `init(coder:)`

Init shouldnt be called and if it is diaplays the fatal error

``` swift
public required init(coder aDecorder: NSCoder) 
```

### `init(letter:sideLength:)`

This init function displays the tile with the letter inside of it

``` swift
public init(letter: Character, sideLength: CGFloat) 
```

#### Parameters

  - Letter: \[in\] the string that will be displayed on the tile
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

## Methods

### `randomize()`

randomize() randomly tilts the tiles to give an asthetic look

``` swift
public func randomize() 
```
