# QuizResultViewController

The view controller for the quiz result screen. Displays result.

``` swift
public class QuizResultViewController: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `resultLabel`

``` swift
@IBOutlet weak var resultLabel: UILabel!
```

### `result`

``` swift
var result = 0
```

## Methods

### `viewDidLoad()`

Loads the view controller and sets the result label to result

``` swift
public override func viewDidLoad() 
```

### `onClickHome(_:)`

Navigates to the quiz title when pressed.

``` swift
@IBAction public func onClickHome(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything
