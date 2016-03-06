## the ideal output
The ideal output of a translation consists of:

1. the original lyrics
2. a phonetic transcription of the lyrics into [IPA](https://en.wikipedia.org/wiki/International_Phonetic_Alphabet)
3. annotations to each word regarding declination and conjugation which enable non-speakers to comprehend the grammatical structure of the original lyrics
4. a word-for-word-translation into german (if the text are not in german)
5. a word-for-word-translation into english (if the lyrics are not in english)
6. a prose translation into german (if the text are not in german)
7. a prose translation into english (if the lyrics are not in english)

The first 5 texts are supposed to be presented as an [interlinear translation](https://en.wikipedia.org/wiki/Interlinear_gloss) which we enter in a standardized format, as *.ilf.

## rules to take into account
Before you write a translation, read the following documents:

+ [conventions concerning interlinear translations](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/blob/master/conventions/conventions%20concerning%20interlinear%20translations.md)
+ [the ilf standard](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/blob/master/conventions/the%20ilf-standard.md) for writing ilf-files
+ [conventions concerning prose translations](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/blob/master/conventions/conventions%20concerning%20prose%20translations.md)

and assure that your input meets the rules described in those files.

## practical hints
For writing ilf-files we recommend to use an editor that works with elastic tabstops (though this is not *absolutely* necessary). 
On Linux you can use [jedit](http://www.jedit.org/), which you can download at http://jedit.org/index.php?page=download. How elastic tabstops are activated in jedit, is described at http://jedit.org/users-guide/indent.html

On Windows you can use CodeBrowser which you can download at http://tibleiz.net/code-browser/download.html
To activate elastic tabstops, take the following steps:

1. Open CodeBrowser
2. In the main menu go on "View"
3. In the dropdown menu click "Options"
4. In the now opening frame on the left side click "global-options.cbc"
5. In the now opening frame click "Languages" and then "default"
6. change the line `elastic-tabstops	= false` to `elastic-tabstops	= true`
7. To make tabs`tops visible in the editor - which is very helpful for entering .ilf - change the line below from `show-tabs	= false` into `show-tabs	= true