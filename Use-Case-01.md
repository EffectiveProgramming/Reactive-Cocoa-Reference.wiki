This one of the first (and simplest) things I am trying to do with RAC.

I am writing an iOS application that has a `UIBarButtonItem` in the toolbar of a `UINavigationController` and instead of using the traditional _target / action_ mechanism to handle tapping on the button, I'd like a tap on the button to instead, create a `RACSignal` and tie into the RAC system.

After digging around for a bit,  I came across the idea of a `RACCommand`. As of [2.4.7](http://cocoadocs.org/docsets/ReactiveCocoa/2.4.7/Classes/RACCommand.html), I can see that `rac_command` was added as a category on a `UIBarButtonItem`.

> A command is a signal triggered in response to some action, typically UI-related.
