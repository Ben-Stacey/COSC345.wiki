# QuizMenuViewController

The view controller for the quiz menu.

``` swift
public class QuizMenuViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `playButton`

``` swift
@IBOutlet weak var playButton: UIButton! 
```

### `backButton`

``` swift
@IBOutlet weak var backButton:UIButton! 
```

## Methods

### `viewDidLoad()`

Loads the view controller

``` swift
public override func viewDidLoad() 
```

### `onClickPlay(_:)`

Navigates to the quiz view controller when pressed.

``` swift
@IBAction public func onClickPlay(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything
