### 2017-11-27

I've decided not to go through the Translation Project for translations.

If you have experience translating files in a po format, then you will be able to skip most of the instructions.

A sample po file (from the GNU coreutils `cp` command)
```
msgid "write error"
msgstr "Schreibfehler"

#: lib/copy-acl.c:54 src/copy.c:1387 src/copy.c:2863
#, c-format
msgid "preserving permissions for %s"
msgstr "Erhalten der Zugriffsrechte für %s"

#: lib/error.c:191
msgid "Unknown system error"
msgstr "Unbekannter Systemfehler"

#: lib/file-type.c:40
msgid "regular empty file"
msgstr "reguläre leere Datei"

#: lib/file-type.c:40
msgid "regular file"
msgstr "reguläre Datei"
```

* You will need the `gettext` package from your OS distribution.
* [Fork the repo](https://github.com/andy5995/rmw#fork-destination-box)
* After you clone your fork, go into the rmw source po/ directory
* run `msginit -i rmw.pot -o ??.po -l ??` (Where ?? is your
 [iso-631-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes))
* At this point, you may open your new .po file and begin adding translations
* When done, make a [pull request](https://github.com/andy5995/rmw/wiki/Contributing#pull-requests)
* Thank you!

For translation updates and discussion, please join the translation team mailing list:<br />
https://sourceforge.net/projects/rmw/lists/rmw-translation_team

### 2017-11-21

Yesterday I learned about the [Translation Project](https://translationproject.org/html/welcome.html). I plan to complete a POT file and submit it for translation.

### 2017-11-18

I added [the required code](https://www.gnu.org/software/gettext/manual/html_node/Adjusting-Files.html#Adjusting-Files) to build `rmw` and test a po file that [Martijn de Boer](https://github.com/sexybiggetje) generously created (nl_NL). It worked!

I'm deleting the `translation_prep` branch. I created that so if I got stuck trying to get a complete build, building from the `master` branch would still work for guests.

I don't believe that will be a problem anymore. Now it's mostly a matter of [changing strings](https://www.gnu.org/software/gettext/manual/html_node/Preparing-Strings.html#Preparing-Strings) and making a [complete en_US.pot (template) file](https://en.wikipedia.org/wiki/Gettext#Translating).


### 2017-11-14

I'm going to begin the process of enabling translations for the messages output by `rmw`.

If you have already helped with translations on other projects, you may be familiar with the process. If not, you will want to familiarize yourself with the [format of a PO file](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html#PO-Files).

I have never done this before. I have been reading about the process on https://www.gnu.org/software/gettext/manual/html_node/index.html

If you are interested in being a part of the `rmw` translating team, please do the following:

* join the [chat room](https://join.slack.com/t/removetowaste/shared_invite/enQtMjU3NTA0NTI2OTgzLTkzMzQxNDhjYzlkM2UxMTA2MzJjNWYyZjAyYzkyNWNmZjJmYWZmYjUyODk2NzNkNzBhMzFjOGZkMTg2MzAxMTM)
* Find the tickets included with [project 1](https://github.com/andy5995/rmw/projects/1). If you are interested in adding a translation in your native language, please open a new ticket called "<language> Add Internationalization support" and let me know that you would like to be notified when a PO file is ready for translating.

From what I have learned so far by reading about the translation process, I need to create a POT file (a template). When this template is completed, translators will use it to make a PO file in his or her native language.

First, I need to check current output strings and verify that they are easy to translate. If not, I need to change them.

