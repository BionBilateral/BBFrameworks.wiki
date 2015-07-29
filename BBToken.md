BBToken is a library that provides classes to duplicate the functionality available through NSTokenField on iOS. The principal class is BBTokenTextView. The class uses text attachments to provide the tokenization functionality. The default appearance tries to match the To field in Mail.app.

BBTokenTextView also provides completion functionality through its delegate. See BBTokenTextViewDelegate for more information.

Custom text attachments must conform to the [BBTokenTextAttachment.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBToken/BBTokenTextAttachment.h) protocol. Custom completion cells must conform to the [BBTokenCompletionTableViewCell.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBToken/BBTokenCompletionTableViewCell.h) protocol.

- [BBTokenTextView.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBToken/BBTokenTextView.h), mirrors the functionality provided by NSTokenField on OSX
- [BBTokenDefaultTextAttachment.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBToken/BBTokenDefaultTextAttachment.h), provides the default appearance of tokens in a BBTokenTextView
- [BBTokenCompletionDefaultTableViewCell.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBToken/BBTokenCompletionDefaultTableViewCell.h), provides the default appearance of completion rows