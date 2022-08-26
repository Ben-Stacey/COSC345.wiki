# MainMenu

``` swift
public class MainMenu: UIViewController 
```

## Inheritance

`UIViewController`, `UIViewController`

## Methods

### `maoriButtion(_:)`

When the maori button is clicked it stores that and displays it on the screen

``` swift
@IBAction public func maoriButtion(_ sender: Any) 
```

#### Parameters

  - any: \[in\] allows method to be sent anything

### `frenchButton(_:)`

When the french button is clicked it stores that and displays it on the screen

``` swift
@IBAction public func frenchButton(_ sender: Any) 
```

#### Parameters

  - any: \[in\] allows method to be sent anything

### `spanishButton(_:)`

When the spanish button is clicked it stores that and displays it on the screen

``` swift
@IBAction public func spanishButton(_ sender: Any) 
```

#### Parameters

  - any: \[in\] allows method to be sent anything

### `start(_:)`

When the start button is clicked the text that is entered into the textfield it stores that as the name.
This also checks that the paramters are filled before entering the next screen

``` swift
@IBAction public func start(_ sender: Any) 
```

#### Parameters

  - any: \[in\] allows method to be sent anything

### `viewDidLoad()`

``` swift
public override func viewDidLoad() 
```

### `getLanguageNum()`

``` swift
public class func getLanguageNum() -> Int
```
