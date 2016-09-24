This article contains some tips/notes that I learned while using RxSwift.

### Use variables
Variables are `behavior subject` wrapper in RxSwift. Behavior subjects are subject that emits the most recently item when an observer subscribes to it. A use case is to create a variable in the MainViewController and pass it to the container view controllers so that all controllers can fire and receive notifications whenever the variable is updated.

```Swift
// creating variable
let coinBalance = Variable(0)

// setting new value to the variable
coinBalance.value = 10

// observe Variables
coinBalance.asObservable
  .subscribe(onNext: { newValue in
    // update the UI with the new coin balance
  }).addDisposableTo(bag)
```

### Avoid strong reference cycle
Using `self` in the observer's subscription callback may create `strong reference cycle`, which may cause memory leaks (trust me, it happens in most cases). Solving this issue is simple - we just do not pass a strong `self` into the callback closure. Code example:

```Swift
// extending the variables example
// we'd like to update the UI when the coin balance is updated
coinBalance.asObservable
  .subscribe(onNext: { [weak self] newValue in
      guard let `self` = self else {return}
      self.coinLabel.text = String(newValue)
  }).addDisposableTo(bag)
```

Since the self is a weak reference here in the closure, we use a `guard` statement to make sure `self` is not equal to `nil`. For more information about the `[weak self]` here, please read the chapter [Automatic Reference Counting](https://developer.apple.com/library/content/documentation/Swift/Conceptual/Swift_Programming_Language/AutomaticReferenceCounting.html#//apple_ref/doc/uid/TP40014097-CH20-ID48) in the official Swift programming guide.

### Resources
[RxSwift github page](https://github.com/ReactiveX/RxSwift)  
[ReactiveX](http://reactivex.io/)  
[Łukasz Mróz's RxSwift tutorial series (4 parts)](http://www.thedroidsonroids.com/blog/ios/rxswift-by-examples-1-the-basics/)
