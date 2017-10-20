## local and global LilyPond-files

The core of every piece is the file *score.ly* This file is something like the skeleton of the sheet. It determines how many voices are in the score, which clef they use, how they are named and how many different midi-files shall be produced. This skeleton is filled with "content" information the *score.ly* fetches ("includes") from other files. It assembles these information to build the score (and the midi-files) we publish at www.nun-singet-und-seid-froh.info. To this end the *score.ly* includes some other files, which have the filename-extension *.ily* (the *i* stands for "include"):

 * *voices.ily* - the tunes and the articulation information
 * *lyrics.ily* - the sung text
 * *meta.ily* - the metatextual information of the piece like *title*, *composer*, *poet*, etc.
 * *output.ily* - some information that specify the layout of the particular piece - the staff-size for example

The information in these files differ from piece to piece, and that's why they are stored "locally", i.e. in the  folder of the particular piece.

But these information are not sufficient for building the sheets of music we produce. There are some other data, that shall be the same for every piece - for example the cover, the footer, of every publication shall have the same style. We use some include files that work just like style-sheets:

 * *header.ily* For that t- some code that assembles the cover page and the header
 * *paper.ily* - style information, e.g. the font we use
 * *sound.ily* - which instruments shall be used within the midi output

These files are needed in every score.ly and that's why they are stored globally in the *include*-folder of our git.

## the directory-structure of the git
When you are on the start page of our git, you see different folders:
 * scores
 * include
 * conventions
 * tools

From reading the paragraphs above you might guess what the include-folder contains - the style-sheet-files that are included into every *score.ly* The scores folder is the most important folder since it contains the musical information of the pieces.