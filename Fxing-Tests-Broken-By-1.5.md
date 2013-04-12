This page is for help fixing the most common things broken by Test::Builder 1.5.

# Code has exposed a bug in Test::Builder 1.5.

* [Report the issue to test-more](issues/new)
* Include a paste of the test failure
* If possible, fix the bug, but [report the issue first](issues/new).

*Do not* hack around the bug in the module.  We want to have that as an extended test suite.

# Code is being too specific about behaviors in Test::Builder 1.5.

For example, expecting a method to return exactly 1 or 0 instead of true or false.

In these cases, you'll be asked to judge if it's worth changing Test::Builder (and thus treating it as our bug as above) or their code.

# TAP formatting changes causing tests to fail

Some tests directly examine the output of the test with regexes.  Test::Builder 1.5 has made some small changes to TAP which can break these tests.

The most common breakage is a TAP version header is now output first, `TAP version 13`.  Many tests assume the plan, `1..X`, will be first.  In these cases you can often put a quick hack to skip the TAP version header.

Fixing these tests, you have some options...

* Change the existing tests
* Adapt the test to [Test::Builder::Tester](https://metacpan.org/module/Test::Builder::Tester)
* Adapt the test to [Test::Tester](https://metacpan.org/module/Test::Tester)

Test::Builder::Tester and Test::Tester have the advantage of shielding the test from small changes to the format.  However, this may be more work.  You be the judge.


# Test::Builder->details and ->summary throws an exception

# Code uses a private method of Test::Builder

# Problem is in an upstream module

Sometimes the problem is in another Test module which is depends on such as Test::Class, Test::TCP or Test::SharedFork.

* Note that it's an upstream problem
* If the upstream module isn't already on the list, add it

# Code is deeply intertwined with Test::Builder's naughty bits

Examples include Test::Aggregate and Test::SharedFork.