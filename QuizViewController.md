# QuizViewController

The view controller for the quiz. Also generates the questions and handles the users answers too.

``` swift
public class QuizViewController: UIViewController 
```

## Inheritance

`UICollectionViewDataSource`, `UICollectionViewDelegate`, `UICollectionViewDelegateFlowLayout`, `UIViewController`

## Properties

### `collectionView`

``` swift
@IBOutlet weak var collectionView: UICollectionView!
```

### `progressBar`

``` swift
@IBOutlet weak var progressBar: UIView!
```

### `scoreLabel`

``` swift
@IBOutlet weak var scoreLabel: UILabel!
```

### `viewModel`

``` swift
var viewModel 
```

### `questions`

``` swift
var questions: [Question] = []
```

### `answerSelected`

``` swift
var answerSelected = false
```

### `isCorrectAnswer`

``` swift
var isCorrectAnswer = false
```

### `points`

``` swift
var points: Int = 0
```

### `index`

``` swift
var index = 0
```

### `questionNums`

``` swift
var questionNums: [Int] = []
```

## Methods

### `viewDidLoad()`

Gets the language phrases from Phrases.plist and creates mulitple questions with answer options.
Once generated they are then added to the collection view.

``` swift
public override func viewDidLoad() 
```

### `viewWillAppear(_:)`

Hides navigation bar

``` swift
public override func viewWillAppear(_ animated: Bool) 
```

#### Parameters

  - animated: animates if bool is true

### `onClickExit(_:)`

Navigates to the quiz title when pressed.

``` swift
@IBAction public func onClickExit(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `onClickNext(_:)`

Goes to the next question if the user has selected an answer. Throws error if not.

``` swift
@IBAction public func onClickNext(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `collectionView(_:numberOfItemsInSection:)`

Returns number of questions.

``` swift
public func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int 
```

#### Parameters

  - collectionView: the collection view to be passed
  - numberOfItemsInSelection: \<\<

#### Returns

  - Int:​ number of questions

### `collectionView(_:cellForItemAt:)`

Sets up the collection view cells to be displayed correctly

``` swift
public func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell 
```

#### Parameters

  - collectionView: the collection view to be passed
  - indexPath: the path to the index

#### Returns

  - UICollectionViewCell:​ the correctly layed out cell

### `collectionView(_:layout:sizeForItemAt:)`

Returns a CGsize with collectionView width and height.

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize 
```

#### Parameters

  - collectionView: the collection view to be passed
  - collectionViewLayout: the UICollectionViewLayout to be passed
  - indexPath: the path to the index

#### Returns

  - CGSize:​ with collectionView width and height.

### `collectionView(_:layout:minimumLineSpacingForSectionAt:)`

Sets up the collection view cells to be displayed correctly

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumLineSpacingForSectionAt section: Int) -> CGFloat 
```

#### Parameters

  - collectionView: the collection view to be passed
  - collectionViewLayout: the UICollectionViewLayout to be passed
  - section: section number

#### Returns

  - CGFloat:​ must be 0

### `collectionView(_:layout:minimumInteritemSpacingForSectionAt:)`

Sets up the collection view cells to be displayed correctly

``` swift
public func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, minimumInteritemSpacingForSectionAt section: Int) -> CGFloat 
```

#### Parameters

  - collectionView: the collection view to be passed
  - collectionViewLayout: the UICollectionViewLayout to be passed
  - section: section number

#### Returns

  - CGFloat:​ must be 0
