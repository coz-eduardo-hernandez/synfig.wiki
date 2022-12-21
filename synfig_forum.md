Okay, Synfig uses Discourse probably because they got it for free or got caught in the momentum. Whatever. Even if Discourse is FOSS, it's full of predatory marketing. Let's work with that anyway.

* https://forums.synfig.org/
* https://synfigtest.discourse.group testing until jan 02 2023
* https://blog.discourse.org/tag/community-management/
* https://blog.discourse.org/tag/getting-started/ videos not text
* https://www.discourse.org/plugins some of them actually may be useful
* https://meta.discourse.org/t/discourse-new-user-guide/96331
* https://github.com/discourse/discourse/blob/main/docs/ADMIN-QUICK-START-GUIDE.md
* https://forum.digikey.com/t/an-unofficial-discourse-user-reference-guide/1125 third party
* https://edgeryders.eu/t/discourse-admin-manual/6647 third party

## Problems
* Poor presentation
    * The current theme is hard to navigate
    * A lot of information without context, both icons and text!
    * There is not enough information in the sidebar to warrant a 'more' button
    * Instead of 'suggested topics' a better word would be 'similar topics' because it doesn't tells based on what the suggestion is done
***
    * The categories page layout is confusing by mixing categories with general lastest posts, and poorly suited for all the current subcategories. Switch to Admin -> Settings -> Basic Setup -> 'desktop category page style': Subcategories with Featured Topics
***
* Poor documentation
    * Discourse doesn't have centralized comprehensive user or admin documentation, just first steps, leaving to communities the search and creation of docs
    * There should be a readme first topic, which explains that the forum has a custom configuration and to set expectations and community guidelines and whatnot
    * Notifications: 'normal' means notif if replies or mention; 'tracking' normal + reply count; 'watching' all replies (why even separate normal and tracking?)
    * Edit have a time limit. Past versions are publicly viewable.
    * Edit format is MarkDown, there's even HTML -> MarkDown conversion on paste
* Unnecessary behavior
***
    * New user badges are baggage. They polute notifications
        * First *
        * Editor
        * Reader (totally not true)
        * Wiki editor
***
    * I love tags, but I don't think they are useful for this forum, there are quite a few tags set, but I don't think anyone is actually using them to browse posts. Admin -> Settings -> Tags -> 'tagging enabled' to false
***
    * Admin -> Settings -> Posting -> 'min topic title length' set to 8 instead of 15
***
    * It would fit best to limit posts to subcategories only
        * Set the category configuration 'Security -> create' to false
        * Set the category config 'Settings -> Show subcategory list above topics in this category' to true
        * This behavior should be documented, and included in Admin -> Customize -> Text -> education.new-topic
        * Together with that, the Tutorials, Assets & Templates, and Plugins should be grouped inside a category titled 'Resources'
        * Show subcategory list above topics in this category
        * This has the issue with blocking the New Topic button if you click on a category, and displaying 'all' subcategory messages does not work anymore
***
* Unexpected automatic behavior
***
    * Disable automatic notifications of posts you've read for 5 minutes. Set Admin -> Settings -> User Preferences -> 'default other auto track topics after msecs': never. Document this at first so users know they can enable it if desired.
***
    * New and Unread top menu items only appear if there's something new or unread, and by default are sandwiched between other items. This changes the layout unexpectedly. Since the functionality may be useful at times, instead of disabling it just move the items to the be the last 2 items.
***
    * Edits has a time limit, and this is not documented. The only reason for us to set this, is to prevent SPAM by account hijacking since edits have a publicly-viewable history. Therefore Sidebar -> Community -> Admin -> Settings -> Posting -> 'post edit time limit' should be 43200 and this should be documented. Likewise Sidebar -> Community -> Admin -> Settings -> Posting -> 'post undo action window mins' should also be 43200 .
***
* Lack of behavior
***
    * For all the categories, subcategories and tags, there's not one for the forums or the website themselves :)
***

## Suggestions
This is stuff that I like, but others may not
* Dark theme by default. Colors on dark look better, and Synfig is a visual app. The title 'Synfig Forums' remains in black currently tho.
***
* Clutter
    * Sidebar -> Community -> Admin -> Settings -> Basic Setup -> categories topics 10 instead of 20 . Is more even this way
    * Sidebar -> Community -> Admin -> Settings -> Basic Setup -> categories topics per period in top summary 10 instead of 20
    * Sidebar -> Community -> Admin -> Settings -> Basic Setup -> categories topics per period in top page 15 instead of 20
***
* Suggested topics are not useful most of the time, or for most users. By default when you enter a topic, you are directed to the first post, and disabling this allows to scroll all the way down to get to the last message, instead of having to use the visually thin scrollbar to get there precisely. It may be helpful to set this for the support category only, and limited to 3. Admin -> Settings -> Basic Setup -> suggested topics to 0
***
* I noticed Konstantin posts repeatedly in the weekly report, if he posts 3 times then he'll get an error, so maybe Admin -> Settings -> Posting -> 'max consecutive replies' should be more than the default of 3, if not already modified
***

## Notes about the Synfig forum
* In sidebar -> Community ... More -> About: shows the admins and mods
* In sidebar -> Community ... More -> Users / Groups: shows the devs
* Default Homepage -> Category is what sucks the most, in the preferences -> Interface. Change to Lastest.

## Notes about the test forum
* There is a 'skip new user onboarding tips and badges' in preferences
