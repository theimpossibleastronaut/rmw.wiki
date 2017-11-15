### 2017-11-14

I'm going to begin the process of enabling translations for the messages output by `rmw`.

If you have already helped with translations on other projects, you may be familiar with the process. If not, you will want to familiarize yourself with the [format of a PO file](https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html#PO-Files).

I have never done this before. I have been reading about the process on https://www.gnu.org/software/gettext/manual/html_node/index.html

If you are interested in being a part of the `rmw` translating team, please do the following:

* join the [chat room](https://join.slack.com/t/removetowaste/shared_invite/enQtMjU3NTA0NTI2OTgzLTkzMzQxNDhjYzlkM2UxMTA2MzJjNWYyZjAyYzkyNWNmZjJmYWZmYjUyODk2NzNkNzBhMzFjOGZkMTg2MzAxMTM)
* Find the tickets included with [project 1](https://github.com/andy5995/rmw/projects/1). If you are interested in adding a translation in your native language, please open a new ticket called "<language> Add Internationalization support" and let me know that you would like to be notified when a PO file is ready for translating.

To prepare strings for translating, I'll be working on a separate branch: https://github.com/andy5995/rmw/tree/translation_prep

From what I have learned so far by reading about the translation process, I need to create a POT file (a template). When this template is completed, translators will use it to make a PO file in his or her native language.

First, I need to check current output strings and verify that they are easy to translate. If not, I need to change them.

