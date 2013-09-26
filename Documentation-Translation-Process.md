# The general process pgRouting use for documentation:
* The developer use [ReStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickstart.html) syntax to write the documentation.
* That documentation is then used with [Sphinx](http://sphinx-doc.org/contents.html) to generate the html, man, pdf, 
* Also using [Sphinx-intl](http://sphinx-doc.org/latest/intl.html) the *.pot files are generated.
* Those *.pot files are used by [Transifex](https://www.transifex.com/projects/p/pgrouting/) and they contain only the strings that need to be translated.
* Translator works with those strings.
* When all the *.pot files have been translated into a language, the mantainers proceed to download the generated *.po files that contain the translated strings
* A little bit of process and we ale able to generate the html, man, pdf for the language downloaded.
 
## Prepare your clone for documentation

mkdir build
cd build
cmake -DWITH_DOC=ON ..
cd ..


## Dont worry for files that are not accepting translations.
Files not accepting translations are marked with a red dot, maybe the file belongs to a previous version of pgrouting, or it was moved from one directory to another. Those files are not erased from the system  so any translated string can be reused.

## English spelling and grammar
Sometimes the developers and the reviewers have typos in the english version, you will see spelling typos  with a wavy red line, unfortunately it is too late to correct them for the current version. So proceed with the translation with the best of your ability.  For the grammar, if you don't understand what is being told, plese check issue to post a comment stating the file, and pasting the English string. If a change has been considered, the string to be translated will be posted on the "instrucctions" for the string.

# Working with small strings

## Choose the small files first.
For "small" I mean the ones that have very few strings to be translated. That will start building up a bank of translated strings that can be used in larger files. To detect a "small" file go to the list of [resources] (https://www.transifex.com/projects/p/pgrouting/resources/) and choose a file with few words or few strings.

## Use "translate button"
The "translate button" comes quite handy, you still have to check the translation, and there is an "undo" button if you think that its better for you to type the translation than to modify the machine's translation.

## Use a "suggestion"
When you work with transifex it builds up a translated string bank and it will show one or more suggestions. If the suggestion is very close to what is needed, use it, and change the translation to the final translation of the string.

## Use "copy button"
Copy the strings are just references like

:ref:\`changelog_2_0\`

## Type a translation
You can just type your translation.

## Check your work before going to the next file
This step is needed, ReStructuredText formatting is in the middle of the sentences and something might be wrong, an extra space, a missing space a missing character \` .
If the file you modified in transifex is **doc--src--changelog--index**
then use these
tools/transifex/download_translation.sh es pgrouting.doc--src--changelog--index
tools/transifex/create_translations.sh 


## Have the English documentation open to get the context of the string 
While translating a file the strings are shown to the left of the screen, but they might be out of order, or code might be between them (code is never translated) and translating a string out of context is quite anoying, so to check the context of the string have:
* [pgRouting English documentation V2.0](http://docs.pgrouting.org/2.0/en/doc/index.html) open, to check the context of the strings (current status: accepting translations).

## Check your work
The translated strings sometimes contain ReStructuredText commands



