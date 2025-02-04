# Inclusion
The base classes and all symbol groups are entirely contained within headers only.

Any symbol group will require either PlainSymbol.hpp or FullSymbol.hpp.  
PlainSymbol.hpp and FullSymbol.hpp both require Symbol.hpp.

# Namespace
The standard way to specify the namespace is to use the shortcut, gr  
e.g. `gr::PlainSymbol`

However, it's possible that there may be other libraries that use this namespace so, to avoid clashes, you can do the following:

1. use `#define GRAMBOL_NO_NAMESPACE_SHORTCUT` before including any Grambol headers, and
2. use the full namespace e.g. `grambol::PlainSymbol`

Note: you can use the full namespace even if you are having no problems with naming clashes and have not done step 1, if you would prefer to do so.

# SFML
Grambol requires [SFML] v3.  
Using the latest version is recommended and can be downloaded [here][SFML Downloads] (the official site).  
If you are still using SFML v2, you can use the "sfml2" branch instead.

Since it uses the Graphics module, you will need to link to (at least) the following libraries:  
**sfml-graphics**, **sfml-window**, **sfml-system**  
or  
**sfml-graphics-d**, **sfml-window-d**, **sfml-system-d** (for debug setups)

If you are linking statically, you will need to link to the static versions (-s) instead as well as manually link to all of those modules' dependencies. See the relevant tutorial in the Getting Started section of the [SFML Tutorials] and also the [official SFML FAQ][SFML FAQ] for more information.






[SFML]: https://www.sfml-dev.org/
[SFML Tutorials]: https://www.sfml-dev.org/tutorials/
[SFML Downloads]: https://www.sfml-dev.org/download.php
[SFML FAQ]: https://www.sfml-dev.org/faq/build-use/#link-static