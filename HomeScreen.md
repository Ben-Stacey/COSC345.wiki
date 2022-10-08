# HomeScreen

View Controller for the Home Screen

``` swift
public class HomeScreen: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `welcomeLabel`

``` swift
@IBOutlet public weak var welcomeLabel: UILabel!
```

### `levelLabel`

``` swift
@IBOutlet weak var levelLabel: UILabel!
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

### `getXp()`

Gets the Users xp number

``` swift
public class func getXp() -> Int 
```

### `increaseXp(amount:)`

Increases xp by the amount parameter

``` swift
public class func increaseXp(amount: Int) 
```

#### Parameters

  - amount: the amount to increase xp by

### `getScore()`

Gets the users total score for the leaderboard.

``` swift
public class func getScore() -> Int
```
