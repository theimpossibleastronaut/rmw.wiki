Translators are encouraged to join the [chat room](https://join.slack.com/t/removetowaste/shared_invite/enQtMjU3NTA0NTI2OTgzLTkzMzQxNDhjYzlkM2UxMTA2MzJjNWYyZjAyYzkyNWNmZjJmYWZmYjUyODk2NzNkNzBhMzFjOGZkMTg2MzAxMTM). We will try to help and answer any questions you may have about the translation process.

## output messages

The process for translating the output messages is a little different, but not very difficult. There are some [po editing utilities](https://www.gnu.org/software/trans-coord/manual/web-trans/html_node/PO-Editors.html) that can be helpful.

If you have experience translating files in a [po format](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html), then you will be able to skip most of the instructions.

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
* run `msginit -i rmw.pot -o ll_CC.po -l ll_CC` (Where ll is your language code and CC is your
 [iso-631-1 language code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes))
* At this point, you may open your new .po file and begin adding translations. You should also change `ASCII` to `UTF-8` in the `Content-Type` line of your .po file if your language needs non-ASCII characters. Be sure to save the file in UTF-8 encoding.
* Add the appropriate line for your language to the [LINGUAS file](https://github.com/theimpossibleastronaut/rmw/blob/master/po/LINGUAS)
* When done, make a [pull request](https://github.com/andy5995/rmw/wiki/Contributing#pull-requests)
* Thank you!

For translation updates and discussion, please join the translation team mailing list:<br />
https://sourceforge.net/projects/rmw/lists/rmw-translation_team