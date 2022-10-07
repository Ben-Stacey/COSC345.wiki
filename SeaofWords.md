# SeaofWords

``` swift
public class SeaofWords: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `questionCounter`

``` swift
@IBOutlet weak var questionCounter: UILabel!
```

### `scoreCounter`

``` swift
@IBOutlet weak var scoreCounter: UILabel!
```

### `progressView`

``` swift
@IBOutlet weak var progressView: UIView!
```

### `questionLabel`

``` swift
@IBOutlet weak var questionLabel: UILabel!
```

### `questionWord`

``` swift
@IBOutlet weak var questionWord: UILabel!
```

### `optionA`

``` swift
@IBOutlet weak var optionA: UIButton!
```

### `optionB`

``` swift
@IBOutlet weak var optionB: UIButton!
```

### `optionC`

``` swift
@IBOutlet weak var optionC: UIButton!
```

### `optionD`

``` swift
@IBOutlet weak var optionD: UIButton!
```

## Methods

### `viewDidLoad()`

``` swift
public override func viewDidLoad() 
```

### `didReceiveMemoryWarning()`

``` swift
public override func didReceiveMemoryWarning() 
```

### `quit(_:)`

``` swift
@IBAction func quit(_ sender: UIButton)
```

### `answerPressed(_:)`

``` swift
@IBAction func answerPressed(_ sender: UIButton) 
```

### `setLanguage()`

``` swift
func setLanguage()
```

### `updateQuestion()`

``` swift
func updateQuestion()
```

### `updateUI()`

``` swift
func updateUI() 
```

### `restartQuiz()`

``` swift
func restartQuiz()
```

### `finishGame()`

``` swift
func finishGame()
```

### `quitGame()`

``` swift
func quitGame()
```

### `setQuestionNumber(qNum:)`

``` swift
public class func setQuestionNumber(qNum:Int) 
```

### `getQuestionNumber()`

``` swift
public class func getQuestionNumber() -> Int 
```

### `setScore(sc:)`

``` swift
public class func setScore(sc:Int) 
```

### `getScore()`

``` swift
public class func getScore() -> Int 
```
