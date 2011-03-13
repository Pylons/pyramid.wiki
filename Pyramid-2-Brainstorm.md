# Intro

As we were discussing porting Pyramid to Python 3, it became clear that we might want to make some other changes at the same time. These changes would be enough to warrant a new major version, aka Pyramid 2. It might from some backward compatibility or make API changes.

**Note: None of these ideas are set in stone.**  These are just some preliminary musings for discussion.

# Python 3

Port to Python 3.2 and 2.7. May remain compatible with 2.6, but not older.

# Paste

The only parts of Paste we use are "paster create", "paster serve", and some utility objects that have been mostly shadowed in `pyramid`. Paste has a lot of cruft going back to 2005 and Cheetah, and many of its features have been spun off into separate packages which are now more up-to-date (WebOb, WebError). We're the de facto maintainers of Paste as Ian Bicking withdraws from package maintenance. The question is whether to continue patching Paste or to extract what we're using into new packages. (Paste will continue to be maintained for existing frameworks.)



# Backward compatibility

Delete code deprecated in Pyramid 1.0: `pyramid.configuration`.