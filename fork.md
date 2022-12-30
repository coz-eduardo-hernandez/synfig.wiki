I didn't want to fork because if it is successful it splits the community. Additionally I've found most forks either are made permanent, or they gobble the old one. Gobbling the old one (if resources are merged) or re-merging would be ideal, under better governance. It seems Synfig's 'governance' is almost an anarchy, where there is no group direction, and no guidelines. It seems there used to be guidelines, but the development was not sustainable so the builders of the guidelines disappeared.

First things first: license. Officially it's GPL 3.0... or later? it seems plenty of code reads GPL v2 or later. I'll just formally use GPLv3 or later.
* License is GPLv3 or later

Second thing: practical workflow. I'd want to maintain it like a long-term branch, instead of a fork. The goal is not to move code away from github, just a fork in github (and it's resources) works fine. That being said, the first choice should be using git in a platform-agnostic way. To keep commits similar, keeping the master branch should be done with 'git fetch' & 'git merge' from upstream (this is what github's sync fork does), not rebase or pull (which could be either merge or rebase). Rebase fucks up history for other people, so they can no longer base their work on yours without rebasing themselves. There is a way to avoid merge commits: branch the fork, merge upstream into that branch, and then squash the branch while merging into the fork. Manual merges are unavoidable. The master branch needs to be Synfig + my changes applied, and if people want to develop they should use the master branch. That being said... if I kept multiple branches for each development feature, it will be hell because I'd have to sync each branch, which will only grow with time... therefore long-lived feature branches are not practical sadly, but at least I can keep it well documented, if cherry-picking is desired. 'Releases' should be done in sync with Synfig, but the last version should also include bugfixes.
* Fork on github
* Develop as planned
* Merge upstream on a branch, then squash-merge to the fork

Third: document ALL changes from the Synfig Project! Yes, even those unrelated to code. That would make future merging of human capital easier.

* For dev docs, maybe read the docs is not ideal; you usually host it in github (which implies git and waiting for pull requests to be reviewed) and has a more rigid structure than a wiki.
* For docs, the idea is similar to code. There's a master branch?
* The first thing should probably be reorganize the dev docs contents in code, docs, 

Either way, first step is actually remaking the autotools build system. Second is updating GPLv3 or later notices. Third is changing the readme.md.