# HUDView

View Controller for the HUD on the Drag and Drop Game

``` swift
public class HUDView: UIView 
```

## Inheritance

`UIView`

## Initializers

### `init(coder:)`

Init shouldnt be called and if it is diaplays the fatal error

``` swift
public required init(coder aDecorder: NSCoder) 
```

### `init(frame:)`

Enables the user interaction for the HUD on the game

``` swift
public override init(frame: CGRect) 
```

#### Parameters

  - frame: \[in\] This is the frame of HUD to be displayed in the game
