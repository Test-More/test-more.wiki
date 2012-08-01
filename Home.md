## What is test-more?

Test::More is the most popular library for writing tests in Perl.

    use Test::More tests => 1;
    is( 1 + 1, 2, "one plus one is two" );

test-more contains four libraries.

[Test::Tutorial](http://search.cpan.org/perldoc/Test::Tutorial) - Let us take you by the hand and walk through writing your first tests in Perl. Testing is not hard, and it's just like writing any other program.

[Test::Simple](http://search.cpan.org/perldoc/Test::Simple) - A gentle introduction to writing tests in Perl using the single most powerful testing function, ok().

[Test::More](http://search.cpan.org/perldoc/Test::More) - Upward compatible with Test::Simple, Test::More provides most of the testing functions you will need. This is your Perl testing bread and butter.

[Test::Builder](http://search.cpan.org/perldoc/Test::Builder) - When Test::More doesn't do it, write your own test functions using Test::Builder!

(test-more is also known as [Test-Simple](http://search.cpan.org/dist/Test-Simple))

Please join us on the [Perl Quality Assurance group](http://groups.google.com/group/perl.qa) and in the [issue tracker](http://github.com/schwern/test-more/issues).  We enjoy hearing from you and use the issue tracker liberally.

## Useful links for contributors...

* Please read our [preferred workflow](https://github.com/schwern/test-more/wiki/Preferred-workflow) for information about how we like to use Git and Github.
* Have a look at some [easy tasks](https://github.com/schwern/test-more/issues?labels=Easy).
* If you're new to Perl and CPAN development, [we have help for how to work on a Perl module](https://github.com/schwern/test-more/wiki/New-To-CPAN-Development).
* [You started work in master and find you want to move it to a branch](https://github.com/schwern/test-more/wiki/Moving-Already-Committed-Work-To-A-Branch)?
* Testing a test library has [some special rules](https://github.com/schwern/test-more/wiki/Writing-tests).