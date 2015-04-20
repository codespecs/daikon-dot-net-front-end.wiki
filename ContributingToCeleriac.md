# Introduction #

Celeriac is developed and maintained by the [Programming Languages and Software Engineering group](http://www.cs.washington.edu/research/plse) at the [University of Washington](http://www.cs.washington.edu/). We welcome feedback and contributions from developers, such as:

  * Enhancement requests and [bug reports](ReportingABug#Reporting_a_Bug)
  * Feedback on documentation
  * Tips and best practices to help new users
  * Example use cases
  * Feedback about supporting other languages targeting the CLR (e.g., IronPython)
  * Patches and features (if you'd like suggestions on what to work on, please contact us).

These can be submitted to the project coordinators [Kellen Donohue](mailto:kellend@cs.washington.edu) and [Todd Schiller](mailto:todd.schiller@gmail.com), or via the [Google User Group](http://groups.google.com/group/celeriac-discuss).

# Building and Running #

The project can be built from Microsoft Visual Studio 2010 or 2012. Open the Celeriac.sln file to get started. The project can then be built as normal. Execute the StartUp project by pressing F5. This will start running Celeriac on a simple HelloWorld program.

# Code Guidelines #

In general, follow the [MSDN C# guidelines](http://msdn.microsoft.com/en-us/library/ms229042.aspx).

## Issue Tracking and Version Control ##

The Celeriac project uses Mercurial for version control; we encourage new contributors to clone the project and submit a pull request. You may also request to be granted commit access.

All tasks should be tracked using the issue tracker located at http://code.google.com/p/daikon-dot-net-front-end/issues/. TODOs written in source code should include the associated issue number, preferably in the form "` TODO(#XX): explanation of what is wrong / needs to be done `", where ` XX ` is the issue tracker number. This single format makes it easy to search for the relevant code for a particular bug number.

When possible, commit messages should include the relevant issue #, similarly, when an issue is marked as fixed the comment should include the corresponding revision #.

## Style ##

The project uses the style described in http://www.sourceformat.com/pdf/cs-coding-standard-bellware.pdf with the following exceptions:
  * Spaces are used instead of tabs; an indent is 2 spaces, and wrapped lines require are doubly indented. Use Visual Studio formatting (Ctrl+E, Ctrl+D) to enforce consistent formatting.
  * 100 character column limit.

## Code Analysis ##

Code Analysis should give no warnings with the Microsoft Basic and Extended Correctness and Design Guidelines. It is OK to suppress a warning, however a reason should be included.

## Test Suite ##

Before committing, ensure that you run and pass the [test suite](RunningTests)
