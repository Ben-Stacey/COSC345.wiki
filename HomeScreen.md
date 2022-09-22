# HomeScreen

View Controller for the Home Screen

``` swift
public class HomeScreen: UIViewController
```

## Inheritance

`UIViewController`, `UIViewController`

## Properties

### `welcomeLabel`

``` swift
@IBOutlet public weak var welcomeLabel: UILabel!
```

## Methods

### `viewDidLoad()`

Loads the View Controller

``` swift
public override func viewDidLoad() 
```

### `viewWillAppear(_:)`

Removes the back button from the top of the view controller

``` swift
public override func viewWillAppear(_ animated: Bool) 
```

#### Parameters

  - animates: \[in\] gives the bool for the animation on the view controller
