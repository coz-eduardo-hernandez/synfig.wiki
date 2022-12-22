## Guidelines
* The commit style is enforced by CI. They are supposed to follow https://www.conventionalcommits.org/en/v1.0.0/ as per GitHub's commitlint
A simple coding style would be nice. For example, using namespace std; was causing a conflict in the definition of byte which was preventing the build with autotools.

I'm not sure if Synfig's goals are stated anywhere, but goals and a roadmap would be nice. A goal could also be to NOT do raster manipulations.

Among the roadmap, getting financing would also be great.

## Toolset
* Maybe it would be good for synfig core to have a verbose mode. For example, it being able to print the command run when exporting with imagemagick would help debugging rn.... but it seems some functions have a 'quiet' variable that is off for releases... wouldn't it be better to use #IFDEF?
* Would be good if Synfig didn't generate images when building if the images are present? Helps with incremental builds

## Devs
Right now, I know there's one lead dev, but I think all the other devs are loosely. It would be nice to have 'leads' for subgroups, for example forum management, doc management, multi-platform support or whatever

## New dev path

## Supporting organizations
https://morevnaproject.org/ tries to support open animation

### People who have merged or have reviewed pull requests in the last 90 days (17 Dec 22)
* rodolforg
* imburgher
* ice0
* morevnaproject
* mohamedAdhamc
* pgilfernandez
* Keyikedalube