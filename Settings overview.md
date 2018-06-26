# _config.yml
This is an overview of the settings present in the ```_config.yml``` file present in your SketchSpace installation.

## Site settings
```title: ```    --   Your site's name.


```timezone: ```  --   Your site's timezone. A list of timezones is at https://en.wikipedia.org/wiki/List_of_tz_database_time_zones . Input whatever is in the 'TZ*' tab of the list.


```tagline: ```   --   Your site's tagline, present on every page.


```url: ``` -- The base hostname & protocol for your site. Your URL.


```author: ```   --   Your name.


```disqus_shortname:   ```  --   Your Disqus shortname. This is for embedding a comments section (if you want one).


```comments: ``` --  If 'true', then your comics will have Disqus comments enabled. If 'false' (default), then there will be no comments section.


```post_title_rendered: ``` -- Determines if the title of each comic post is rendered. Default is 'true'.


```web_title_is_img: ``` -- Determines if the title of the website is an image or text. Default is 'true'.


```nav_buttons_are_img: ``` --    Determines if the navigation buttons of the site are images or unicode. Default is 'false'.


```web_title_path: ``` -- If the website title is an image, then the image at this path will be supplied.


```nav_button_path: ``` -- If the navigation buttons are images, then the buttons will be retrieved from this folder. Buttons should be named "nav_left.png" and "nav_right.png".


```trial_mode: ```  -- Meant for use on the demo site only. Disable this.

## Social (optional)


```facebook: ```    --   URL to your Facebook


```twitter: ``` --   URL to your Twitter


```github: ```  --   URL to your GitHub


```googleplus: ```   --   URL to your Google+ (ha!)


```instagram: ```   --   URL to your Instagram

## Contact (optional)


```phone: ``` --  Your phone number in your contact info (if you want it visible to begin with).


```email: ``` --  Your email address in your contact info (if you want it visible to begin with).


```phone_enabled:    ```    --    If set to 'true', then the phone number field will appear in your site's contact info section. Default is 'false'.


```email_enabled:    ```    --    If set to 'true', then the email address field will appear in your site's contact info section. Default is 'false'.

## Jekyll settings


```baseurl: ``` --   If you're not hosting in a folder, set this to blank. If not, put the FOLDER ONLY into the baseurl field. Example: "/comics"


```gems: ```    --    This is for installing Jekyll plugins. Almost all plugins won't work on GitHub Pages (meanwhile GitLab Pages doesn't limit you), so only use this for self hosting or GitLab Pages/some other service. If you use GitHub Pages, check this page of the allowed plugins: https://help.github.com/articles/adding-jekyll-plugins-to-a-github-pages-site/


```paginate: ```    --    This is for setting how many comics appear on each page. If you set this to something other than '1', then the 'Random comic' button will break. If you want to change this for whatever reason, either rename the button to 'Random page' or just get rid of it.