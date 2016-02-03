This pages explains which programmes are needed to effectively contribute to nun-singet-und-seid-froh and how you can get and install them.

In the process from entering the notes into your computer to the publication of the sheet in the MediaWiki of www.nun-singet-und-seid-froh.info a few different programmes work together to make the job most convenient you. A short description might give you a rough idea of this process and of the functions of each programme:

#typesetting
The basic needs of our edition - the typesetting of the notes - are fulfilled by [LilyPond](www.lilypond.org). Lilypond is a text-based which produces the pdf and the midi files we publish in the end. To , we reccommend to use the editor [Frescobaldi](www.frescobaldi.org). It is relatively convenient and open to be extended by snippets written in Python (a programming language).

#building
For building the sheets with Lilypond from a bunch of different input files and for nameing the output-files in a standardized way we use [make](https://www.gnu.org/software/make/).

#publishing
For publishing the files we have written a small Python-script that produces a standardized output we use to write the MediaWiki-entry. (it automatically produces the infobox and the category links) So if you want to collaborate by publishing finished sheets of music you need to install [Python](www.python.org)

#coordinating the collaboration
As you already found out the whole work preparing the publication is coordinated using the version controll system [git](www.git-scm.com) on [github](www.github.com). That is why you need a github-account.
