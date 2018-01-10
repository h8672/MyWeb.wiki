# Status page
I continue to add updates to this page and then make a different page where I move these updates when a month or 3 changes to make some bigger changelogs for different years. I don't personally think it will be that big of a project, but I think my view of this might change at a time.

Status: **Slowly starting to make this**

## Update 2: 10.1.2018
Added personal portfolio to the page and I think I will start making the project now. I plan on starting by adding admin functions like create a log file where messages will end up when changes are made and add line to file. They are used in the admin pages when required.

## Update 1: 13.5.2017
Added project plan, it looks good for me. Haven't made RSS feed before and not sure if I can read RSS feed with JS. I think of finding and adding some of the techniques to the another page because I'm not at my PC right now. So I keep making plans a little longer.

## Update 0: 13.5.2017
I added some folders to the site. I think I will be naming the style and script files for certain use and link them to the pages where they are in use using a compile style or script file. I try to first implement as much as possible stuff in CSS to speed the preview and then make the needed javascript to make actions.

* Project folder contains pages for administration use. These pages you should only be able to access when you are using a server where the website is.
    * View folder contains pages that common viewers use. The shared content is in here
        * Styles folder contains all CSS files.
        * Scripts folder contains all JS files.


### CSS plan
Like background.css will only have styles for a background. I think of using classes to make more information about them like when I add "dark" class, it will recognize that this style is not to use and uses the next one in the file.

* <body class="theme1"> and in css you make a style like .theme1 {/*Content*/}
* <body class="dark theme1"> and in css you make a style like .dark.theme1 {/*Content*/}

I didn't remember the exact ways to implement this, but I learned more about it in stack**overflow** http://stackoverflow.com/questions/5796654/css-rule-to-apply-only-if-element-has-both-classes

### JS plan
Like before, I would make a styleswitch.js file. In it is a function that takes two strings and checks which one is in the current HTML parent object class and switches it to other each time this object is clicked.

* <div class="change">Hello text<div onClick="styleswitch('change', 'changed')">Click</div></div>
* <div class="changed">Hello text<div onClick="styleswitch('change', 'changed')">Click</div></div>

Note: in a block with a class change could be a minimized style of this style class, and when it is changed it is an extended style for this class. I think of using this in a blog.


