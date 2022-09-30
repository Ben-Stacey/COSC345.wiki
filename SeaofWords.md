# SeaofWords

View Controller for Sea of Words
``` swift
public class SeaofWords: UIViewController 
```

## Inheritance

`UIViewController`

## Methods
 Method that calls 
- viewDidLoad

### `viewDidLoad()`

Method that calls
- updateUI
- updateQuestions

``` swift
public override func viewDidLoad() 
```

### `didReceiveMemoryWarning()`

``` swift
public override func didReceiveMemoryWarning() 
```

### 'quit()'

Action that allows users to quit the minigame on button press 

``` swift
 @IBAction func quit(_ sender: UIButton){
        self.dismiss(animated: true, completion: nil)
    } 
```
### 'answerPressed()'

Action that determines which button is pressed nd if the answer is the right answer
Parameters : 
-_ sender: UIButton

``` swift
  @IBAction func answerPressed(_ sender: UIButton) {
}
```

### 'updateUI()'

The method that checks the language and current progress of the minigame and updates questions and possible answers accordingly

``` swift
  func updateUI(){
}
```

### 'updateQuestions'

The method that checks what the currently selected language is and  displays elements from the question array associated with that language

``` swift
  func updateQuestion(){
}
```

### 'restartQuiz'

The method responsible for allowig the user to restart the quiz, clears current progressa and score by setting the variables score and questionNumber to 0 and calls the method
updateQuestions()

``` swift
  func restartQuiz(){
}
```
