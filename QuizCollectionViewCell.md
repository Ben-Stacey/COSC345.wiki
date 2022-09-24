# QuizCollectionViewCell

Handles the selected option and highlights it so the user can tell they pressed it.

``` swift
public class QuizCollectionViewCell: UICollectionViewCell 
```

## Inheritance

`UICollectionViewCell`

## Methods

### `prepareForReuse()`

Resets option borders to 0

``` swift
public override func prepareForReuse() 
```

### `onClickOptionA(_:)`

Selects option A and highlights it

``` swift
@IBAction public func onClickOptionA(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `onClickOptionB(_:)`

Selects option B and highlights it

``` swift
@IBAction public func onClickOptionB(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `onClickOptionC(_:)`

Selects option C and highlights it

``` swift
@IBAction public func onClickOptionC(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `onClickOptionD(_:)`

Selects option D and highlights it

``` swift
@IBAction public func onClickOptionD(_ sender: Any) 
```

#### Parameters

  - sender: allows method to be sent anything

### `changeBorder(selectedOption:)`

Highlights the border of the selected option

``` swift
public func changeBorder(selectedOption: SelectedOption) 
```

#### Parameters

  - selectedOption: the answer option selected (A, B, C, D)

### `updateBorder(myView:borderWidth:)`

Highlights the view/option

``` swift
public func updateBorder(myView: UIView, borderWidth: CGFloat = 0) 
```

#### Parameters

  - myView: the UIView to be highlighted
  - borderWidth: 0 if not passed
