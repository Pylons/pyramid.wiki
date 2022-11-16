An audit of several Pylons Project packages in November 2022, as part of an effort to update branch names to modern coding conventions.

See https://github.com/Pylons/pyramid/issues/3712 for discussion


| Package | Workflow/CI Status | Branch Migration PR | Test Coverage | Test Notes |
| --- | --- | --- | --- | --- |
| [pyramid](https://github.com/Pylons/pyramid) | [GitHub Workflows](https://github.com/Pylons/pyramid/blob/master/.github/workflows/ci-tests.yml) | [#3713](https://github.com/Pylons/pyramid/pull/3713) Submitted| 2.7, 3.8-3.10 | Win 3.8 Fails |
| [pyramid_debugtoolbar](https://github.com/Pylons/pyramid_debugtoolbar) | [GitHub Workflows](https://github.com/Pylons/pyramid_debugtoolbar/blob/master/.github/workflows/ci-tests.yml) | [#378](https://github.com/Pylons/pyramid_debugtoolbar/pull/378) Submitted | 2.7; 3.4-3.9 | fail/abort on 3.4 |
| [pyramid_mailer](https://github.com/Pylons/pyramid_mailer) | [Travis](https://github.com/Pylons/pyramid_mailer/blob/master/.travis.yml) | [#100](https://github.com/Pylons/pyramid_mailer/pull/100) submitted | 3.4-3.9 | fail on 3.7 |
| [pyramid_mako](https://github.com/Pylons/pyramid_mako) | [GitHub Workflows](https://github.com/Pylons/pyramid_mako/blob/master/.github/workflows/ci-tests.yml) | [#58](https://github.com/Pylons/pyramid_mako/pull/58/checks) Submitted | lint; 3.7-3.10 | fails on lint | 
| [pyramid_tm](https://github.com/Pylons/pyramid_tm) | [GitHub Workflows](https://github.com/Pylons/pyramid_tm/blob/master/.github/workflows/ci-tests.yml) | [#84](https://github.com/Pylons/pyramid_tm/pull/84) Submitted | 3.7-3.10 | TBD |
| [pyramid-cookiecutter-starter](https://github.com/Pylons/pyramid-cookiecutter-starter) | [GitHub Workflows](https://github.com/Pylons/pyramid-cookiecutter-starter/blob/latest/.github/workflows/ci-tests.yml) | [#117](https://github.com/Pylons/pyramid-cookiecutter-starter/pull/117) Submitted | 3.6-3.9 | TBD |
| [deform](https://github.com/Pylons/deform) | [GitHub Workflows](https://github.com/Pylons/deform/blob/main/.github/workflows/ci-tests.yml) | main branch already "main" | 3.6-3.9 | NA |
| [hupper](https://github.com/Pylons/hupper) | [GitHub Workflows](https://github.com/Pylons/hupper/tree/master/.github/workflows) | [#77](https://github.com/Pylons/hupper/pull/77) Submitted | 2.7; 3.5-3.9 | Multiple test files by OS |
| [pyramid_exclog](https://github.com/Pylons/pyramid_exclog) | [GitHub Workflows](https://github.com/Pylons/pyramid_exclog/blob/master/.github/workflows/ci-tests.yml) | [#43](https://github.com/Pylons/pyramid_exclog/pull/43) Submitted | 3.7-3.10 | NA |
| [pyramid_jinja2](https://github.com/Pylons/pyramid_jinja2) | [GitHub Workflows](https://github.com/Pylons/pyramid_jinja2/blob/master/.github/workflows/ci-tests.yml) | [#166](https://github.com/Pylons/pyramid_jinja2/pull/166) Submitted | 3.7-3.10 | NA |
| [pyramid_retry](https://github.com/Pylons/pyramid_retry) | [Travis](https://github.com/Pylons/pyramid_retry/blob/master/.travis.yml) | [#23](https://github.com/Pylons/pyramid_retry/pull/23) Submitted | 2.7; 3.4-3.9 | NA |
| [waitress](https://github.com/Pylons/waitress) | [GitHub Workflows](https://github.com/Pylons/waitress/blob/master/.github/workflows/ci-tests.yml) | [#390](https://github.com/Pylons/waitress/pull/390) Submitted | 3.7-3.10 | NA |
| [webob](https://github.com/Pylons/webob) | [GitHub Workflows](https://github.com/Pylons/webob/blob/master/.github/workflows/ci-tests.yml) | [#441](https://github.com/Pylons/webob/pull/441) Submitted | 3.7-3.10 | NA |
| [webtest](https://github.com/Pylons/webtest) | [GitHub Workflows](https://github.com/Pylons/webtest/blob/master/.github/workflows/ci-tests.yml) | [#247](https://github.com/Pylons/webtest/pull/247) Submitted | 3.7-3.10 | NA |
