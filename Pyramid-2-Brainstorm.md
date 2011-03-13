# Intro

As we were discussing porting Pyramid to Python 3, it became clear that we might want to make some other changes at the same time. These changes would be enough to warrant a new major version, aka Pyramid 2. It might from some backward compatibility or make API changes.

**Note: None of these ideas are set in stone.**  These are just some preliminary musings for discussion.

# Python 3

Port to Python 3.2 and 2.7. May remain compatible with 2.6, but not older.

# Paste

The only parts of Paste we use are "paster create", "paster serve", and some utility objects that have been mostly shadowed in `pyramid`. (and ``paste.fileapp``.) Paste has a lot of cruft going back to 2005 and Cheetah, and many of its features have been spun off into separate packages which are now more up-to-date (WebOb, WebError, PasteOb). We're the de facto maintainers of Paste as Ian Bicking withdraws from package maintenance. The question is whether to continue patching Paste or to extract what we're using into new packages. (Paste will continue to be maintained for existing frameworks.)

"paster create" can be extracted to a new utility. Revamp the application-template code. Add validators for interactive template variables. Rename "application template" to "application skeleton" because the word template can be mistaken for a template file. Keep Tempita for templating? It does add an unnecessary dependency, but on the other hand it keeps compatibility with non-Pyramid frameworks that use it. Jeff Hammel has also put some work into a "paster create" alternative -- what is it?

"paster serve" can be extracted to a new utility. Would YAML be a better config format than INI? It can handle type conversions and nested structures, which INI can't. Logging is compatible with it, at least in Python 2.7 and 3.2 (dictConfig). Pyramid requires pipelines for error middleware, and YAML can express that directly as a nested structure. (On the other hand, it's useful for the application config to be top-level).

Should these utilities be under one command-line script (paster)? We could call it "glue" -- "Glue is the new Paste." It would have entry points for "create" and "serve", as well as those provided by the user or plugins. Alternatively, we could make top-level packages Create and Server with their own command. (Glue and Create are unregistered in PyPI; Serve is registered by James Gardner, a Pylons developer who may be willing to give up the name.) Another possibility for a command name is "karnak" (the ancient Egyptian city of temples). "skeleton" could also be a command name for a create command.

loadwsgi, loadserver, loadapp, and BetterConfigParser need better names. loadapp and loadserver need to be more documented and less recursive. BetterConfigParser needs to handle "%(here)s" automatically and do everything else loadapp does, so that people don't have to reinvent this. On the other hand, a YAML format would obviate it, and I think it has a better substitution syntax? Configuration should be more automatic: not just with "paster serve" but with all commands that take a config file.

## Marko's YAML config

This YAML config format is from Marco, a precursor to Pyramid. We wouldn't use it as-is but it gives a general idea.

    main:
     component: pipeline
     config:
       apps: [ first, auth, core ]
    
    first:
     component: gzip-middleware
    
    auth:
     component: auth-middleware
    
    core:
     component: cascade
     config:
       apps: [ static, dynamic, app ]
    
    static:
     component: static
     config: { directory: foo }
    
    dynamic:
     component: pyramid
     config: { templates: foo }
    
    app:
     component: pyramid
     config:
       templates: bar

"New 'component' types can be created and plugged in via entry points.
Each component type has a schema, so you can tell when some concrete
configuration that tries to use it is wonky and you can theoretically
generate forms or simple Q&A scripts from a preselected set of schemas
that would spit out a configuration file. It'd need a good bit of work to give it feature parity with
PasteDeploy/PasteScript though."

# Templating

Make Chameleon, Mako, and PasteDeploy optional. Pyramid itself doesn't need formal dependencies that are only used by some application templates. These can be provided by pyramid_template_chameleon and pyramid_template_mako packages. PasteDeploy is not required when instantiating a Pyramid app directly. Akhet is becoming the "Pylons-like" Pyramid framework, which means that Pyramid itself can pare down some batteries if it wishes.

# Backward compatibility

Delete code deprecated in Pyramid 1.0: `pyramid.configuration`.

# Non-ideas

Suggestions to simplify Pyramid by removing major features like Traversal or ZCA (Interfaces) will not be considered. These features are fundamental to Pyramid's goals. The complexity of the manual will be dealt with by higher-level frameworks such as Akhet, Khufu, and (TurboGears successor: Orion?), which can have simpler manuals. The complexity of the code, you'll just have to get used to.