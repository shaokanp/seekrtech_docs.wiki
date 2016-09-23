Instantiating a UIView from xib file is much complex in Swift than in Objective-c, due to Swift's language constraint. We cannot assign a `UIView` generate by xib file to `self` in the constructor like how we did in Objective-c. Instead, we can create a new `UIView` by a static function, for example, `UIView.instanceFromXibFile("file name")` to retrieve a new `UIView` . And then setup the newly created view.
I created a simple UIView extension and protocol to simplify this procedure. The steps are as following:

1. Create a regular UIView subclass that implement the `InstantiableFromNib` protocol. To conform the protocol, this class must override the `setup()` method, containing the initialization logic (e.g. set subview's corner radius, set rx_callback)
2. Create the xib file of this view. Note that the xib file name should be the same as the view's class name.
3. Use the `instanceFromNib` method defined in the `UIView+CreateFromNib.swift` to instantiate this new view. 

Example code:
```swift
UIView.instanceFromNib(PostFeedbackView.self) 
// PostFeedbackView is the name of the new UIView subclass, which implements the `InstantiableFromNib` protocol
```
