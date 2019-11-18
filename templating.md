# why use templates at all?
When we create a score of a new piece we want to use pre-defined *templates*. Templates do not only safe work in the creating process, moreover they also define a standardized, uniformed way of presenting our edition. And that is a very important feature, because of everything which hangs together with automatized access to our data. Why is that important? For instance, you might think of the following possible scenarios:

1. Templates make it easier to find errors in the input.

2. Think of a musicologist interested in digital humanities who wants to use our edition to analyze some interesting features of christmas music. If our pieces are present in a standardized way with the standard used being defined by our templates, this will grant accessibility to computer-driven methods of investigation.

3. If we want to change anything of our layout, we want to overwrite the layout settings in every score automatically. That's only possible when the data is uniformly and well structured.

4. Consequent use of templating will help migrating the edition into other electronic formats. Today, we are convinced that LilyPond and LaTex are the best languages to serve the aims of our edition. But there might be times when other software occurs, which is even better. In this possible very-long-term future scenario we will praise uniformity of our input for saving us a lifetime of annoying work by enabling automatic processes of converting our pieces into the new format.

# how to choose (find) the suiting template for your piece
The templates are located in the `master`-branch in the root-directory `templates`. This directory is structured by sub-directories in up to 3 levels: 

A) The subdirectories on the first level are named by the number and names of the voices the templates *contain*. For example the directory `SATB` contains all templates for a mixed choir of four voices Soprano, Alto, Tenore and Basso, while the directory `SSAATTBB` contains all templates for a mixed choir of eight voices (Soprano I and II, Alto I and II, Tenore I and II, Basso I and II).

B) The subdirectories on the second level are intended to differentiate the ways, how these voices are *grouped* in the score: Round brackets indicate that the voices in the bracket appear in a common staff, square brackets indicate that the voices in the bracket appear in a common staffgroup. To illustrate this, have a look at the directory-structure of the eight-voice-templates SSAATTBB:
```
templates
|-SSAATTBB
  |
  |-(SS)(AA)(TT)(BB)  - *Four staves with two voices each*
  |-SSAATTBB          - *Eight staves with one voice each*
  |-[SS][AA][TT][BB]  - *Four staff groups, each with two staves (each staff containing one voice)*
  |-[SATB][SATB]      - *Two staff groups with four staves (a piece with double-choir)*
```
For an illustration look at the following score based on the `[SS][AA][TT][BB]` template:
![example of the [SS][AA][TT][BB] template](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/blob/master/tools/%5BSS%5D%5BAA%5D%5BTT%5D%5BBB%5D.png)

C) The subdirectories on the second level are differentiating different types of templates. Up to now, there are two types of templates: `modern` and `mensural` templates. Maybe, further types might be added in the future.

The `mensural`-templates are used to create scores of pieces originally set in mensural notation. The differences to the `modern`-template are the following:

1. The `mensural` templates have a so-called incipit showing the first notes of the piece in this mensural-notation.
2. The barlines in `mensural` templates only occur in the lyrics and not in the staff -- since the concept of bars was invented later, many music originally written in mensural notation is operating with a looser rhythmic structure, with notes often ringing across bar-borders (which actually didn't exist for the composer). So writing this music in modern notation (with barlines) would be a bit of a misleading anachronism. That's why we use a common compromise to print the barlines in the lyrics (for giving modern singers a well-known orientation), but not in the bars (to remind singers of the original barless concept of music the composer used when they wrote the piece).

This is an example of a score based on the `mensural` template:
![example for a score based on the mensural template](https://github.com/nun-singet-und-seid-froh/nun-singet-und-seid-froh/blob/master/tools/mensural.png)