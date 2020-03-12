I'm Ivan Polyacov and this is my code library which I'm making and using in my games and other projects since early 2000x at Apus Software. It is used in many games including [Spectromancer](https://store.steampowered.com/app/22500/Spectromancer/), [Astral Heroes](https://store.steampowered.com/app/488910/Astral_Heroes/) and others. Most code I wrote myself, but some minor parts were taken from other sources. This library is published under the BSD-3 license, so feel free to use it either "as is" or copy&paste any fragments you want.

Please keep in mind that I wrote this code for myself, so while there are many stable and convenient parts, there are also many unfinished, untested, poorly commented or just bad parts. I really hope to make things better: more tests, documentation, refactoring etc., and it would be really helpful if you can support my development at Patreon:

https://www.patreon.com/ApusGameEngine

Title sponsor of development:

[![Embarcadero](http://apus-software.com/engine/embarcadero.png)](https://www.embarcadero.com/products/delphi)

This release was possible because of support of my patrons:

* Rad72
* Евгений Румянцев
* Алексей Воронин

and others...

## Content
* [[Base Library]]
    * [[Library Units]]
* [[Game Engine]]
    * [[Engine Units]]
    * [[UI System]]
* [[Other resources]]

## Philosophy

I'm a fan of KISS and "least power" principles, so you may find my code quite different from what's usually can be found in Delphi projects. Here are some of rules I'm trying to follow:

* Don't make dependencies from things which aren't really needed (for given needs). No useless unit dependencies. No useless libs.

* Don't even bond to Delphi compiler - the code shouldn't be wasted if I need to switch to another compiler/platform.

* Keep internal dependency as low as possible. Use soft links to make it more modular.

* Don't use classes when they're not needed or not obviously beneficial.

* Create simple and convenient APIs.

* Don't use explicit memory operations without obvious necessity. Use automatic types wherever possible (for example, dynamic arrays instead of heap allocation).

* Make it easy for debugging.
