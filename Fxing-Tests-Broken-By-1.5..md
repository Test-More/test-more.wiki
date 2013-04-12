This page is for help fixing the most common things broken by Test::Builder 1.5.

# Code has exposed a bug in Test::Builder 1.5.

# Code is being too specific about behaviors in Test::Builder 1.5.

For example, expecting a method to return exactly 1 or 0 instead of true or false.

In these cases, you'll be asked to judge if it's worth 

# TAP formatting changes causing tests to fail

# Test::Builder->details and ->summary throws an exception

# Code uses a private method of Test::Builder

# Code is deeply intertwined with Test::Builder's naughty bits

Examples include Test::Aggregate and Test::SharedFork.