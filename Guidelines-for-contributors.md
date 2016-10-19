Ghojo wants to represent the [GitHub API](https://developer.github.com/v3/) using the same design goals as [Mojolicious](http://mojolicious.org) and re-using the Mojolicious base code as appropriate. Instead of creating or reusing a general framework such as Moose to divide things into classes and attributes, I want to create something that's naturally designed for the task (and probably useless for any other task).

## Design goals

1. Spend more time thinking and cogitating about design than typing code.
1. The programmer doesn't have to know the API.
1. The programmer experience is more important than the creator experience. We do the hard work so you don't have to.
1. Programmers get answers by asking questions (e.g. methods over hash keys)
1. We do extra work for better diagnostics (i.e. checking that a user or repo exists for operations on that repo)
1. Avoid exceptions. Use return value objects with identity and attributes to signal success and failure (and propagate those)
1. Don't work too hard to be general when specificity would work better.
1. [Curry](http://stackoverflow.com/q/36314/2766176) when you can.
1. Provide a command-line tool similar to [ojo](http://mojolicious.org/perldoc/ojo) with shortcuts
1. Everything Unicode aware
1. Make it easy for programmers to create targeted tools without a lot of boilerplate.
1. Contain as much of the necessary code in the distro as reasonable.
1. Consider a Ghojo local Mojo server. Don't get in the way of that.
1. Make it easy to contribute for the competent programmer, but don't optimize for the contributor if that violates other design goals.
1. Reduce the number of abstractions and frameworks. Stay very close to the bare metal of the API.

## Perl specific rules

1. Perl 5.24.0 at least, but likely to require the latest stable perl. 
1. [Subroutine signatures](https://www.effectiveperlprogramming.com/2015/04/use-v5-20-subroutine-signatures/), oh yeah. 
1. [Postfix dereferencing](https://www.effectiveperlprogramming.com/2014/09/use-postfix-dereferencing/) whenever possible. 
1. Be very thoughtful about the inclusion of dependencies outside of Perl core and Mojolicious.
1. Re-use parts of [Mojolicious](http://mojolicious.org), such as EventEmitter, Container, Selectors, and so on.
1. Reimplement some modules for tweaks, additions, and deletions suited to Ghojo. 
1. Support method chaining and the return of null objects for errors in the middle.

## How to contribute

Realize that in the early design phases, most code might be thrown away. The design goals are much more important than code.

* For small fixes and adjustments, a pull request is works. I'm not going to turn away other sorts of communications, but PRs are easy.
* Rebase before your pull requests.
* Work in branches to make merges easier.
* Ask about big changes before you start a bunch of work. [Open an issue](https://github.com/briandfoy/ghojo/issues).
* Write tests to demonstrate the deficiency, then fix it. This is kinda like TDD but not really.
* I have [a style guide](https://github.com/briandfoy/ghojo/wiki/Coding-style-guide).

## Specifically disallowed

Mostly these complicate the contributor experience.

* Dist::Zilla.
* Moose
* Things that use Moose.