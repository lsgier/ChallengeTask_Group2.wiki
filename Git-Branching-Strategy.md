What I would suggest is the following:

We bascially have two branches: master and dev (and maybe feature branches)

+ master: This is a branch that always consists of a code base that has been tested and verified.
+ dev: This branch is our "integration branch": If we implemented new features we can push it to this branch. After testing and verifying that it's stable, we can merge it to the master branch.
+ feature branch: If a feature we would like to include is rather big, we could create a subbranch (of the dev branch) and work there.

The important thing in my opinion is to pull everytime someone starts working and to push everytime someone stops working. This is in my opinion the best way to reduce merging conflicts.

Tell me what you think.
(Livio)

Riccardo: sounds very good. So, we are always syncronizing our Laptop with the dev branch?

Livio: Sort of. I just saw that you (Riccardo) and Michi created their own branch. This is not really necessary (unless you propose a different branching strategy).
You either push directly to dev or you push to a subbranch of dev (if certain features, like implementing vDHT or things like that take longer, a subbranch makes sense, like "feature-vDHT").
If dev is stable and passed enough tests, we merge it to the master branch. Master is never edited directly.