This page is for help fixing the most common things broken by Test::Builder 1.5.

# Code has exposed a bug in Test::Builder 1.5.

* [Report the issue to test-more](issues/new)
* Include a paste of the test failure
* If possible, fix the bug

*Do not* hack around the bug in the module.  We want to have that as an extended test suite.

# Code is being too specific about behaviors in Test::Builder 1.5.

For example, expecting a method to return exactly 1 or 0 instead of true or false.

In these cases, you'll be asked to judge if it's worth 

# TAP formatting changes causing tests to fail

# Test::Builder->details and ->summary throws an exception

# Code uses a private method of Test::Builder

# Problem is in an upstream module

Sometimes the problem is in another Test module which is depends on such as Test::Class, Test::TCP or Test::SharedFork.

* Note that it's an upstream problem
* If the upstream module isn't already on the list, add it

# Code is deeply intertwined with Test::Builder's naughty bits

Examples include Test::Aggregate and Test::SharedFork.