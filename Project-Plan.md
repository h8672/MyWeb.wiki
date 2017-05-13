# About project
I had a website that fit me quite well, but I want it to be a bit more simple to add items to it, so now I'm making this project and try some of the stuff I haven't used before in any project. I keep making this project during my free time and progress might stop for a week or so.

## Plans

### Tree of objects I need to make.

* Main page.
    * Updates changes and shows the 10 latest additions on this page.
* Blog post page.
    * Takes blog post data.
        * Title, description and text containing possible links and images.
        * Writer & Contributors.
        * Maybe text could have a markdown converter to HTML... (I like markdown)
    * When posted, adds a date and time to the post.
    * Saves in a file all the posts that any user can view. (RSS feed? https://cyber.harvard.edu/rss/rss.html)
* Blog page.
    * Shows blog posts in this page.
    * From latest to oldest.
    * Latest post is most visible, taking total width of space.
    * Latest post is shown in a popup if it's been posted within 1 or so hours.
    * Reads a blog post file with JS.
* Project post page.
    * Takes project post data.
        * Title, description and text containing possible links and images.
        * Writer & Contributors.
        * Maybe text could have a markdown converter to HTML... (I like markdown)
        * When posted, adds a date and time to the post.
    * Saves in a file all the posts that any user can view. (RSS feed? https://cyber.harvard.edu/rss/rss.html)
* Projects page.
    * Show Project posts in this page.
    * From oldest to latest.
    * Show closer post in big view and make other posts smaller.
    * Reads a project post file with JS.
* Contact change page.
    * Owner name.
    * Owner picture?
    * Email where people post things to contact you.
    * Contact cards.
        * Title text.
        * Picture address.
        * Description text.
        * Link.
* Contact page.
    * Website owner name.
    * Email, maybe hidden email? Annoying email form?
    * Authors contact cards that contain title and link.
        * Linkedin account link.
        * Github account link.

### Sum of objects required to create the website by the plan.

* RSS feed reader and writer:
    * Order the feed by publish date.
    * Show 10 of them in a page at a time.
    * Combine 2 or more RSS feeds.
* Template pages:
    * Site template.
        * Header.
        * Top picture.
        * Navigation bar.
            * Admin bar. Only added to admin pages.
            * Viewer bar.
        * Possible sidebar.
        * Body.
        * Footer navigation bar.
            * Viewer bar. Show only text.
        * Footer notes.
    * Contact site template.
        * Website owner name.
        * Website owner picture.
        * Contact cards (Recommended by me).
        * Email (Optional), cards replace this really well.
* Template objects:
    * Post template. (Either blog or project, need same components)
        * Title.
        * Description.
        * Text containing possible links and images.
        * Writer & Contributors.
        * Time and date.
    * Contact card template.
        * Title.
        * Picture.
        * Description.
        * Link.
* Template forms:
    * Blog post.
    * Project post.
    * Contact page.
        * Contact card form.
    * Form preview. (Optional, but could be nice and could take complete HTML code from it and add it to the feed)


