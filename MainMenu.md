# MainMenu

``` swift
class MainMenu: UIViewController 
```

## Inheritance

`UIViewController`, `UIViewController`

## Properties

### `label`

Declarations for UI elements

``` swift
@IBOutlet public weak var label: UILabel!
```

#### Parameters

  - label: outlet for the label
  - textfield: outlet for the textfield
  - start: outlet set for the start button

### `textfield`

``` swift
@IBOutlet public weak var textfield: UITextField!
```

### `start`

``` swift
@IBOutlet public weak var start: UIButton!
```

### `language`

``` swift
var language = ""
```

### `name`

``` swift
var name = ""
```

### `label`

``` swift
@IBOutlet weak var label: UILabel!
```

### `textfield`

``` swift
@IBOutlet weak var textfield: UITextField!
```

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

Loads the View Controller

``` swift
public override func viewDidLoad() 
```

### `setLanguageNum(l:)`

Setter method for languageNum

``` swift
public class func setLanguageNum(l:Int) 
```

### `getLanguageNum()`

Getter method for languageNum

``` swift
public class func getLanguageNum() -> Int 
```

### `getLanguage()`

Getter method for language

``` swift
public class func getLanguage() -> String 
```

### `setLanguage(lang:)`

Setter method for language

``` swift
public class func setLanguage(lang:String) 
```

#### Parameters

  - lang: \[in\] sends the language string

### `getName()`

Getter method for name

``` swift
public class func getName() -> String 
```

### `setName(nam:)`

Setter method for name

``` swift
public class func setName(nam:String) 
```

#### Parameters

  - n: \[in\] sends the name string

### `getLangSelected()`

Getter method for langSelected

``` swift
public class func getLangSelected() -> Bool 
```

### `setLangSelected(lang:)`

Setter method for langSelected

``` swift
public class func setLangSelected(lang:Bool) 
```

#### Parameters

  - ls: \[in\] sends the language bool

### `getNameSelected()`

Getter method for nameSelected

``` swift
public class func getNameSelected() -> Bool 
```

### `setNameSelected(name:)`

Setter method for nameSelected

``` swift
public class func setNameSelected(name:Bool) 
```

#### Parameters

  - ns: \[in\] sends the name bool

### `maoriButton(_:)`

``` swift
@IBAction func maoriButton(_ sender: Any) 
```

### `frenchButton(_:)`

``` swift
@IBAction func frenchButton(_ sender: Any) 
```

### `spanishButton(_:)`

``` swift
@IBAction func spanishButton(_ sender: Any) 
```

### `startButton(_:)`

``` swift
@IBAction func startButton(_ sender: Any) 
```

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```
