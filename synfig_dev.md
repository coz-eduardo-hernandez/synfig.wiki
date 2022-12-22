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

### New dev path
* ReadME.md
    * Clean up the top level of the repo
    * Remove links to installing the binaries
    * Remove link to building/installing from source
    * Link to the main dev manual
    * The [Contribute] link should read [How to contribute code] instead
    * Add this info to Readme
* Issue labels
    * Remove the 'good first issue' label and just keep the 'easy' label
    * The 'fixed' label, does it have a use?
    * 'invalid' label is not needed. I understand it's a default label as per https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels but it's best to just close issues. This would be helpful if there was a multistep/multidev process to handle issues.
* Synfig dev docs
   * The first section should be titled 'How to contribute'
   * There should be a subsection to contribute code
   * All of these except the end result are suggestions! it's worded as an obligation
   * The current manual starts with 'read this carefully' in a condescending manner
   * The current manual also asks people to learn Synfig before touching the code!
   * It also has too much text! a joke or two is fine, but it's littered with extraneous stuff
   * Shit is also told more than once, such as when telling ppl to open issues
   * Don't tell people to read code structure, just leave it there for them to peruse
   * Why does it end thanking you for the patience? did you make people hold doing nothing or gave them so much information they had to use conscious effort to read the whole thing?
* Actual path
    1. Introduce yourself in the forum. If you have issues at any time, please ask for help there
    2. Build the code
    3. Go check easy issues. You can tell you are working on something if you want pointers
    4. Point to code style guide and test suite, before contributing back code
    5. Commit message guidelines
    5. Pull request guidelines

* https://forums.synfig.org/t/this-is-why-synfig-has-few-new-devs/13685/11
* https://forums.synfig.org/t/how-to-get-started-with-contributions/13694/2
* https://forums.synfig.org/t/hello-im-new-here/13664
* https://forums.synfig.org/t/im-just-starting-out-why-do-none-of-my-png-image-files-show-up-in-the-synfig-file-system/13606
* https://forums.synfig.org/t/frustrated-with-tutorials-not-working/13583
* https://forums.synfig.org/t/improvements-for-the-forums/13462/14
* https://forums.synfig.org/t/are-there-nightly-builds-artifacts-available-in-github/13526
* https://forums.synfig.org/t/having-some-problem-in-building/13456/10
* https://forums.synfig.org/t/how-and-where-to-start/13455/2
* https://forums.synfig.org/t/synfig-newbie-mrbouzouki/13335/2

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