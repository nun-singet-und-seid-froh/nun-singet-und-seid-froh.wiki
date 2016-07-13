If you want to proofread a piece there are two possible scenarios with different implications on what you have to do:
Scenario 1: The piece is not published at www.nun-singet-und-seid-froh.info yet. Scenario 2: The piece is already published at www.nun-singet-und-seid-froh.info.

## Case 1: The piece is not published at www.nun-singet-und-seid-froh.info yet
In that case there is a branch for that piece on www.github.com/nun-singet-und-seid-froh. It is supposed to be named according to the pattern
`scores/title_of_the_piece/composer_surname,_composer_prename` (using lowercase letters only)

If there is no such branch, look for similar named branches (you can do that by clicking on "branches" at the homepage of our GitHub repository and then choosing "All branches"). Maybe the person who added the piece initially made a mistake naming the branch.
If you found the branch the piece is committed to, execute the following steps:

1. In a Terminal change to your nun-singet-und-seid-froh-GitHub-directory.
2. Switch to the branch by typing `git checkout *the_branch_name*`.
3. With `git status` check that you switched correctly.
4. Fetch the contents of the branch with `git pull`.
5. Do the edits you want to do (in Frescobaldi or any editor you prefer).
6. Before committing the changes, check whether you are on the correct branch (and didn't switch in between) with `git status`.
7. When you are in the directory of the piece commit the changes with git `add .` and `got commit`.
8. In the now opening text file describe the your changes.
9. Push your edits with `git push`.

##Case 2: The piece is already published at www.nun-singet-und-seid-froh.info.
In that case the branch is supposed to be merged and retired and you won't find it anymore in the git. 

1. For making sure no accidents take place, double-check that as described in Case 1. If the branch should still exist, proceed as described in Case 1.
2. In a Terminal change to your nun-singet-und-seid-froh-GitHub-directory.
3. Switch to the master branch with `git checkout master`.
4. Actualize your local master branch with `git pull`.
5. create a new branch with `git checkout -b *name_of_the_branch` where the the name of the branch fits to the pattern `scores/title_of_the_piece/composer_surname,_composer_prename` (using lowercase letters only).
6. Perform the steps 5.-9. of Case 1.