# ViewController

View Controller for the minigames

``` swift
public class ViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Initializers

### `init(coder:)`

Creates an instance of the game to be played

``` swift
public required init(coder aDecorder: NSCoder) 
```

#### Parameters

  - NSCoder: \[in\]declares the interface used by concrete subclasses to transfer objects and other values between memory

## Properties

### `language`

``` swift
var language = ""
```

## Methods

### `viewDidLoad()`

viewDidLoad() loads the view controller with what we want to see. In this case it loads the game and level we are playing

``` swift
public override func viewDidLoad() 
```
