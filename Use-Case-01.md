This one of the first (and simplest) things I am trying to do with RAC.

I am writing an iOS application that has a `UIBarButtonItem` in the toolbar of a `UINavigationController` and instead of using the traditional _target / action_ mechanism to handle tapping on the button, I'd like a tap on the button to instead, create a `RACSignal` and tie into the RAC system.

Previous experience led me to recall the [Command Pattern](http://en.wikipedia.org/wiki/Command_pattern) and sure enough I soon came across the idea of a [`RACCommand`](http://cocoadocs.org/docsets/ReactiveCocoa/2.4.7/Classes/RACCommand.html).

> A command is a signal triggered in response to some action, typically UI-related.

I can see that `rac_command` was added as a category on [`UIBarButtonItem`](https://github.com/ReactiveCocoa/ReactiveCocoa/blob/master/ReactiveCocoa/UIBarButtonItem%2BRACCommandSupport.h).


