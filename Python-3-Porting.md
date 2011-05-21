Port to Python 3.2. Should remain compatible with 2.5, but not older.  This requires porting (or replacing) any Pyramid dependencies that aren't already ported too.  Ideally, ports would not require a "translation" (via 2to3 or 3to2) but instead would use a single codebase that will run under 2 and 3 (perhaps with the help of the "six" library).

# Pyramid dependencies

* Chameleon (already works under Py2.5 and Py3.2 afaik)
* Mako (already works under Py2.4-Py3.2 afaik)
* MarkupSafe (already works under Py2.4-Py3.2 afaik)
* Paste (not ported, not sure if worth it to port, maybe replace; see [[Pyramid 2 Brainstorm]])
* PasteDeploy (not ported, not sure if worth it to port, maybe replace; see also [[https://github.com/wsgicabal/wiseguy]]; and [[Pyramid 2 Brainstorm]])
* PasteScript (not ported, not sure if worth it to port, maybe replace; see also [[https://github.com/wsgicabal/wiseguy]] and [[Pyramid 2 Brainstorm]]).
* repoze.lru (not ported; in 3.2 there is an lru cache implementation that we can use instead)
* translationstring (Joe Dallago is porting for GSOC 2011)
* venusian (not ported)
* WebOb (Joe Dallago is porting for GSOC 2011)
* WebTest (not ported)
* zope.component (Joel Bohman is porting a subset as zope.registry for GSOC 2011; also see [[http://permalink.gmane.org/gmane.comp.web.zope.devel/26373]])
* zope.configuration (not yet ported; see [[http://permalink.gmane.org/gmane.comp.web.zope.devel/26373]])
* zope.deprecation (unknown)
* zope.event (reportedly ported, see [[http://permalink.gmane.org/gmane.comp.web.zope.devel/26373]])
* zope.i18nmessageid (unknown)
* zope.interface (ported)
* zope.schema (not yet ported; see [[http://permalink.gmane.org/gmane.comp.web.zope.devel/26373]])

