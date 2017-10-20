This page describes how you get the source-code (i.e. the LilyPond-files) of a piece published at www.nun-singet-und-seid-froh.info. If you are interested in the pdf- or midi-files only, it might be much more convenient for you to look up the piece at www.nun-singet-und-seid-froh.info itself.

For downloading the LilyPond-files of a piece there are three options depending on your preferences:

## Option 1: download the repository as zip
On https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh click on the "Download ZIP"-button on the upper right. Unzip the downloaded file and go to the directory of the piece you need.
If you are interested in just one piece this method might be a bit wooden-hammerish, since you get *all* pieces published at *nun singet und seid froh* that way. But if you need multiple - or even all - files of the project, that method might be fine. Another advantage is that you don't need to care about directory-structure of the files.

## Option 2: copy the files manually
The most "narrow" option is to manually copy the files needed for compiling the piece from the [website of our repository](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/tree/master/scores). That way you will need to download only a small amount oft data, but this method has another (probably bigger) inconvenience:
If you want the files to compile correctly, you have to reproduce a part of the directory structure of our git on your computer. In order to get correctly compiling LilyPond-files, you need to copy the following folders and files:
```
nun-singet-und-seid-froh
|-scores
|  |-the-title-of-the-piece
|    |-the-title-of-the-piece_(the-name-of-the-composer)
|      |-score.ly
|      |-voices.ily
|      |-lyrics.ily
|      |-meta.ily
|      |-output.ily
|–include
  |-header.ily
  |-paper.ily
  |-sound.ily 
```
If you want to have more detailed information about the directory-structure, have a look at [the structure of the source code](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/wiki/the-structure-of-the-source-code)

## Option 3: clone the git
If you think you will want to contribute to the project (i.e. editing or adding pieces) it might be best to clone the complete git repository, as described in [installation requirements](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/wiki/installation-requirements#minimum-requirements).