This is one of the first (and simplest) things I am trying to do with RAC.

I am writing an iOS application that has a `UIBarButtonItem` in the toolbar of a `UINavigationController` and instead of using the traditional _target / action_ mechanism to handle tapping on the button, I'd like a tap on the button to instead, create a `RACSignal` and tie into the RAC system.

Previous experience led me to recall the [Command Pattern](http://en.wikipedia.org/wiki/Command_pattern) and sure enough I can see that `rac_command` was added as a category on [`UIBarButtonItem`](https://github.com/ReactiveCocoa/ReactiveCocoa/blob/master/ReactiveCocoa/UIBarButtonItem%2BRACCommandSupport.h). I dig in and find the [`RACCommand`](http://cocoadocs.org/docsets/ReactiveCocoa/2.4.7/Classes/RACCommand.html) property documentation

> A command is a signal triggered in response to some action, typically UI-related.

and then come across [Understanding and Using RACCommand](http://codeblog.shape.dk/blog/2013/12/05/reactivecocoa-essentials-understanding-and-using-raccommand/) focussed on the obvious.

