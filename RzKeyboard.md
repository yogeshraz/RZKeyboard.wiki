# RZKeyboard
Easy to use Drag and drop RzToolbar file in your project. 
These Class working with UITextFiled and UITextView both.
check out demo project for better understanding.

# How To Use
RzToolbar *toolbar = [RzToolbar defaultToolbar];
toolbar.navigationButtonsTintColor = [UIColor blackColor];
toolbar.mainScrollView = self.scrollView;
toolbar.inputFields = @[self.textField1, self.textField2, self.textField3, self.textView, self.textFieldDatePicker, self.textFieldPickerView];