# DragNDrop

``` swift
class DragNDrop: UIViewController 
```

## Inheritance

`UIViewController`

## Properties

### `questions`

``` swift
var questions: [Question] = []
```

### `isCorrectAnswer`

``` swift
var isCorrectAnswer = false
```

### `points`

``` swift
var points = 0
```

### `index`

``` swift
var index = 0
```

### `tile`

``` swift
@IBOutlet weak var tile: UIView!
```

### `tile2`

``` swift
@IBOutlet weak var tile2: UIView!
```

### `tile3`

``` swift
@IBOutlet weak var tile3: UIView!
```

## Methods

### `viewDidLoad()`

``` swift
override func viewDidLoad() 
```

### `handlerOne(gesture:)`

``` swift
@objc func handlerOne(gesture: UIPanGestureRecognizer) 
```

### `handlerTwo(gesture:)`

``` swift
@objc func handlerTwo(gesture: UIPanGestureRecognizer) 
```

### `handlerThree(gesture:)`

``` swift
@objc func handlerThree(gesture: UIPanGestureRecognizer) 
```
