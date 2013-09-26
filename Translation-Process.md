## The general process pgRouting use for documentation:
* The developer use [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) syntax to write the documentation. These are the ``*.rst`` files are located in the ``doc`` directories located in the source tree and at the top level ``doc`` tree.
* That documentation is then used with [Sphinx](http://sphinx-doc.org/contents.html) to generate the html, man, pdf, 
* Also using [Sphinx-intl](http://sphinx-doc.org/latest/intl.html) the ``*.pot`` files are generated.
* Those ``*.pot`` files are used by [Transifex](https://www.transifex.com/projects/p/pgrouting/) and they contain only the strings that need to be translated.
* Translator works with those strings.
* When all the ``*.pot`` files have been translated into a language, the mantainers proceed to download the generated ``*.po`` files that contain the translated strings
* A little bit of process and we ale able to generate the html, man, pdf for the language downloaded.

Translations to japanese are going to be used as examples along this wiki, I decided on japanese because  that way you can focus on what is being translated and what is not.

## The Translators Process
* [[Tools for the Translator]]
* [Before you start] (Translation Before you start)
* [Working with small strings](Translations Working with small strings)
* [Check your work](Translation Check your work)
* [Troubleshooting](Translation troubleshooting)




