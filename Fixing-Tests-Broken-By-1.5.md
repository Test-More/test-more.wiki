This page is for help fixing the most common things broken by Test::Builder 1.5.

# Code has exposed a bug in Test::Builder 1.5.

* [Report the issue to test-more](http://github.com/schwern/test-more/issues/new)
* Include a paste of the test failure
* If possible, fix the bug, but [report the issue first](http://github.com/schwern/test-more/issues/new).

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

If you see this error...

```
Results are not stored by default (saves memory).  Consider using the
statistical methods of the TB2::History object instead, accessable
as Test::Builder->history.
```

This is a deliberate behavior change in Test::Builder 1.5.  `Test::Builder->details` and `Test::Builder->summary` now no longer work by default and will throw the above error.  This decision was to save memory.

Set `PERL5OPT=-MCarp::Always` when running the tests to see where the call is coming from in the library.  It seems there are some interesting tricks being played with the summary to figure out if the last test passed.

You have two choices...
* Use a [TB2::History statistical method](https://metacpan.org/module/MSCHWERN/Test-Simple-1.005000_005/lib/TB2/History.pm#Statistics) instead.
* Turn on event storage.

The former is preferred.  For example, often `summary` and `details` are used merely to find out how many tests were run which can be replaced with `Test::Builder->new->history->test_count`.  Sometimes you'll want a statistic we don't provide, in which case please [report that](http://github.com/schwern/test-more/issues/new) and we'll look into adding it.

Keep in mind the test will have to check if history is available.

    my $tb = Test::Builder->new;
    if( $tb->can("history") ) {
        my $history = $tb->history;
        ...code using TB2::History...
    }
    else {
        ...original code using $tb->details or $tb->summary...
    }

Here's [an example](https://github.com/schwern/Test-Sims/commit/2e077d4b082a15374f2b52e4893f3f6299e2b79a).

The alternative, turning on event storage, is ugly.  There's a [request to make it less so](http://github.com/schwern/test-more/issues/315).

# TB2::Counter is missing

This existed in an early alpha and has gone away.  You'll probably want to use TB2::History via `Test::Builder->new->history`.  As above, check if `$builder->can("history")`.

# Attempt to set a plan but a plan was already set.

pdl - this affects about half a dozen modules - is this to do with TAP changes?

# Code uses a private method of Test::Builder

Change it to use public functions.  Common examples include...

* `Test::Builder->_print($out)` change to `note()` or `my $fh = Test::Builder->output; print $fh $out;`
* `Test::Builder->_try` change to use `eval { ... }`.


# Problem is in an upstream module

Sometimes the problem is in another Test module which is depends on such as Test::Class, Test::TCP or Test::SharedFork.

* Note that it's an upstream problem
* If the upstream module isn't already on the list, add it


# Code is deeply intertwined with Test::Builder's naughty bits

Examples include Test::Aggregate and Test::SharedFork.