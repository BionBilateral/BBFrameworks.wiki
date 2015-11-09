`BBMediaPickerViewController` serves the same purpose as `UIImagePickerController` for browsing a user's media. The media picker needs to be presented within a `UINavigationController` and does not dismiss itself in response to user interaction. The client is responsible for presentation and dismissal through the delegate methods.

```objc
#import <BBFrameworks/BBMediaPicker.h>

@interface MyObject () <BBMediaPickerViewControllerDelegate>

@end

@implementation MyObject

- (void)mediaPickerViewController:(BBMediaPickerViewController *)viewController didFinishPickingMedia:(NSArray<id<BBMediaPickerMedia> > *)media; {
    [viewController.presentingViewController dismissViewControllerAnimated:YES completion:nil];
}
- (void)mediaPickerViewControllerDidCancel:(BBMediaPickerViewController *)viewController {
   [viewController.presentingViewController dismissViewControllerAnimated:YES completion:nil];
}

- (void)presentMediaPickerFromViewController:(UIViewController *)fromViewController {
    BBMediaPickerViewController *viewController = [[BBMediaPickerViewController alloc] init];

    [viewController setDelegate:self];
    [viewController setAllowsMultipleSelection:YES];
    [viewController setHidesEmptyMediaGroups:YES];

    [fromViewController presentViewController:[[UINavigationController alloc] initWithRootViewController:viewController] animated:YES completion:nil];
}

@end
```