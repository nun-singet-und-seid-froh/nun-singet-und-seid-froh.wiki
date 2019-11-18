This pages explains which programmes are needed to effectively contribute to nun-singet-und-seid-froh and how you can get and install them. All tools we use are free and open source.

In the process from entering the notes into your computer to the publication of the sheet at www.nun-singet-und-seid-froh.info a few different programmes work together to make the job most convenient. A short description might give you a rough idea of this process and of the functions of each programme. Within the project there are a lot of different tasks to do, with different requirements in installed programmes and skills. If you are just beginning to contribute, it might be best to start with LilyPond, Frescobaldi and git.

**1. typesetting**
The basic needs of our edition - the typesetting of the notes - are fulfilled by [LilyPond](www.lilypond.org). Lilypond is a text-based note-setting-programme which produces the pdf and the midi files we publish in the end. We reccommend to use the editor [Frescobaldi](www.frescobaldi.org). It is relatively convenient and since we use frescobaldi ourselfes, chances we can help you with problems are highest when you use frescobaldi, too.

**2. writing commentaries**
For writing commentaries we use LaTex. When we want to publish a score with commentaries we use lilypond-book to integrate the LilyPond output in LaTex.

**3. publishing**
For building the sheets with Lilypond from a bunch of different input files and for naming the output-files in a standardized way we use [make](https://www.gnu.org/software/make/).

For publishing the files we have written a small Python-script that produces a standardized output we use to write the MediaWiki-entry. (it automatically produces the infobox and the category links) So if you want to collaborate by publishing finished sheets of music you need to install [Python](www.python.org)

**4. coordinating the collaboration**
As you already found out the whole work preparing the publication is coordinated using the version control system [git](www.git-scm.com) on [github](www.github.com). That is why you need a github-account.

## installation guide
### minimum requirements
1. download and install **LilyPond** from http://www.lilypond.org/download.html, at least version 2.19.22
2. download and install **git**
    - for Windows you can use GitHub Desktop: https://desktop.github.com/
    - on Linux use your package manager to install `git` e. g. `sudo apt-get install git`. Afterwards configure git  according to https://help.github.com/articles/set-up-git/
3. create a **GitHub** account at https://github.com/join
4. **clone our repository** by following the description at https://help.github.com/articles/cloning-a-repository/
5. download and install the **Garamond EB** font from https://bitbucket.org/georgd/eb-garamond/downloads

### additional programmes
#### for easy input (strongly recommended)
If you have been creating scores with LilyPond before and if you know a way which is more convenient to you than using Frescobaldi you do not have to use Frescobaldi. In any other case we strongly recommend to use Frescobaldi.

+ download and install **Frescobaldi** from [http://frescobaldi.org/download](http://frescobaldi.org/download)

#### for writing commentaries (including translations)
+ download and install **LaTex** following a link at [https://latex-project.org/ftp.html](https://latex-project.org/ftp.html)

#### for publishing pieces (not necessary if you just start contributing to the project)
+ download and install **make** from [https://www.gnu.org/software/make/](https://www.gnu.org/software/make/)
+ download and install **Python**, version 2.x, from [https://www.python.org/downloads/](https://www.python.org/downloads/)