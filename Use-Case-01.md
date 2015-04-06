This one of the first (and simplest) things I am trying to do with RAC.

I am writing an iOS application that has a `UIBarButtonItem` in the toolbar of a `UINavigationController` and instead of using the traditional _target / action_ mechanism to handle tapping on the button, I'd like a tap on the button to instead, create a `RACSignal` and tie into the RAC system.
