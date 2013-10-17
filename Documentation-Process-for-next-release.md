## The general process pgRouting used for documentation for the "next" release of pg routing:
+ [Transifex](https://www.transifex.com/projects/p/pgrouting/) has the current release of the documentation.

  * The "Current Release Documentation" remain on Transifex until the new release candidate is ready.

+ Developers work on the documentation for the next release using [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html):

  * A Developer will create documentation of a "new function"
  * A Developer will modify documentation of a "modified function" maybe because of changes in the functionality
  * An English reviewer will modify documentation for typos or grammar.
  * User's and translators findings of typos and grammar are posted on [Issue 200] (https://github.com/pgRouting/pgrouting/issues/200)

+ Preparing Transifex and github for the "next release candidate":

  * [Transifex](https://www.transifex.com/projects/p/pgrouting/) managers download the "current release translations".
  * Update github of the "current release" (master) with the latest translation.
  * Documentation for the "next release" is uploaded into [Transifex](https://www.transifex.com/projects/p/pgrouting/)
  * [Transifex](https://www.transifex.com/projects/p/pgrouting/) managers download the "next release translations".
  * Update github of the "next release candidate" (develop?) with the latest translation.

+ Preparing Transifex for the "next release":

  * [Transifex](https://www.transifex.com/projects/p/pgrouting/) managers download the "next release translations".
  * Update github of the "next release candidate" (develop?) with the latest translation.


+ "New Release" is announced
* The developer use [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) syntax to write the documentation.
* That documentation is then used with [Sphinx](http://sphinx-doc.org/contents.html) to generate the html, man, pdf, 
* Also using [Sphinx-intl](http://sphinx-doc.org/latest/intl.html) the ``*.pot`` files are generated.
* Those ``*.pot`` files are used by [Transifex](https://www.transifex.com/projects/p/pgrouting/) and they contain only the strings that need to be translated.
* Translator works with those strings using the process bellow.
* When the translator finishes a language, the git hub mantainers proceed to download the generated ``*.po`` files that contain the translated strings and commit them in git hub and update the documentation page.
* Users can create their translation using:

    tools/transifex/create_translation.sh jp

Translations to japanese are going to be used as examples along this wiki, I decided on japanese because  that way you can focus on what is being translated and what is not.

## The Translators Process
* [[Tools for the Translator]]
* [Before you start] (Translation Before you start)
* [Working with small strings](Translations Working with small strings)
* [Check your work](Translation Check your work)
* [Which file is next?] (Translations Which file is next?)
* [Troubleshooting](Translation troubleshooting)

# Links
 * [pgRouting Wiki](https://github.com/pgRouting/pgrouting/wiki)