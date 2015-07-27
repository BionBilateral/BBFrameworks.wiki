BBKit contains classes and categories that extend the UIKit and AppKit frameworks.

### iOS
- [BBDatePickerButton.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/BBDatePickerButton.h), a `UIButton` subclass that manages a `UIDatePicker` as its `inputView`
- [BBNextPreviousInputAccessoryView.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/BBNextPreviousInputAccessoryView.h), a `UIView` subclass that manages a `UIToolbar` containing next, previous, and done `UIBarButtonItem` instances; similar to Safari's input accessory view that shows up when entering form data
- [BBPickerButton.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/BBPickerButton.h), a `UIButton` subclass that manages a `UIPickerView` as its `inputView`
- [BBTextField.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/BBTextField.h), a `UITextField` subclass that provides edge insets for text, left view, and right view
- [UIAlertController+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIAlertController%2BBBKitExtensions.h), method to create a `UIAlertController` from the provided `NSError` instance
- [UIBarButtonItem+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIBarButtonItem%2BBBKitExtensions.h), provides methods to create fixed and flexible space `UIBarButtonItem` instances
- [UIColor+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIColor%2BBBKitExtensions.h), provides methods to create `UIColor` instances from hexadecimal strings, and create random RGB and RGBA colors
- [UIFont+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIFont%2BBBKitExtensions.h), provides methods to retrieve custom fonts sized to match the provided text style
- [UIImage+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIImage%2BBBKitExtensions.h), provides methods to resize, tint, render with color, and blur images as well as check them for alpha
- [UIView+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIView%2BBBKitExtensions.h), provides methods to retrieve a recursive array of all subviews for a view
- [UIViewController+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/iOS/UIViewController%2BBBKitExtensions.h), provides methods to obtain the correct view controller for presentation

### OSX
- [NSAlert+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/OSX/NSAlert%2BBBKitExtensions.h), provides methods to create a `NSAlert` instance from the provided `NSError` instance
- [NSColor+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/OSX/NSColor%2BBBKitExtensions.h), provides methods to create `NSColor` instances from hexadecimal strings and create random RGB and RGBA colors
- [NSImage+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/OSX/NSImage%2BBBKitExtensions.h), provides methods to resize, tint, render with color, and blur images as well as check for alpha

### Shared
- [BBBadgeView.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/BBBadgeView.h), a `UIView`/`NSView` subclass that draws a badge, similar to Mail.app unread count
- [BBGradientView.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/BBGradientView.h), a `UIView`/`NSView` wrapper around `CAGradientLayer`
- [BBKitColorMacros.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/BBKitColorMacros.h), provides macros to quickly create RGB, RGBA, HSB, HSBA, W, WA, and hexadecimal colors
- [BBView.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/BBView.h), a `UIView`/`NSView` subclass that can draw borders and background color with configurable border width and color
- [NSURL+BBKitExtensions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBKit/NSURL%2BBBKitExtensions.h), provides methods to access values tied to various `NSURL` resource keys