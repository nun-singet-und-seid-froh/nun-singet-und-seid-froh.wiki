Each score has a *revision number*. This number is defined in the `meta.ily` file of the score and gets printed on the bottom right of the last page of the score, next to the date of the last edit. The revision number is versioning the score. (At https://nun-singet-und-seid-froh.info, only the latest revision is provided, but the source code of each version is kept in the github repository at https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/)

The revision number consists of three numbers, each divided by a dot: `major.minor.patch`:

+ `major`: This is increased with every major change of the score, i.e. changes, adding or removing stanzas, or changes of the music beyond small typos. The first published revision has `1` as its `major`.
+ `minor`: This is increased with every minor change of the score, affecting the textual or musical essence either the lyrics or the of the music: Changing typos in the lyrics, changing accidents, changing typos affecting single notes, changes of slurring, barring, tempo or style statements, and the like.
+ `patch`: This is increased, whenever the visual appearance of the score sheet changes in any way, but the musical or textual "essence" is not changed. For instance, if an implicit accident is declared explicitly, or if the voices are grouped in a different number of staves, or the score's pagination is changed, this would be considered a `patch` change.

