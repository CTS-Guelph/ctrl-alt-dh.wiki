_Learn the basics of creating a simple online journal with the Pelican static site generation using this step-by-step tutorial. This lesson was created for the Digital Pedagogy Institute 2025 workshop._

# Install Pelican

_For detailed installation instructions, see: [https://docs.getpelican.com/en/latest/quickstart.html](https://docs.getpelican.com/en/latest/quickstart.html)._

**1. Open Terminal**

```
python -m pip install "pelican[markdown]" 
```

**2. Create a folder for your journal**

```
mkdir -p ~/desktop/my-journal 
cd ~/desktop/my-journal 
```

**3. Create your first project**

Run the following command to create a skeleton version of your site. 
```
pelican-quickstart 
```
Answer the questions about your site (e.g. title), accordingly.

**4. Create your first journal article**

In the directory articles, create a new document titled my-first-article.md 
Copy and paste the following info into the document.
Then save the file as **my-first-article.md**.
```
Title: My First Review
Category: Issue 1
Date: 2025-08-16
Author: Hazel
Tags: pelican, workshop
## Journal Workshop 

Today, we'll be learning how to customize a theme to create a basic journal. 
```

**5. Generate your site**

In terminal, run the following command:

```
pelican content
```

**6. Preview your site**

In terminal, open a second tab and run following command:

```
pelican --listen 
```
Open a browser (e.g. Firefox or Chrome), and navigate to: **http://localhost:8000/**
If all is well, you should see your new website!

# Switch Default Themes

Pelican has two default themes: simple and notmyidea.
If you would like to customize these themes, you can download the source code via GitHub here: [Pelican's Default Themes](https://github.com/getpelican/pelican/tree/main/pelican/themes).

You can change themes using the peliconconf.py file settings. 

1. Try it! Add this line to your Config file.

```
THEME = 'notmyidea.” 
```
2. To see the changes, in Terminal rerun the command `pelican content` and refresh the http://localhost:8000/ browser page.

# Download a custom theme

There is a community-run repository of custom themes, which you can find here: [Pelican Themes](https://github.com/getpelican/pelican-themes).

Let's try it!

1. Download the custom Hyde theme: [https://github.com/jvanz/pelican-hyde](https://github.com/jvanz/pelican-hyde).
On the GitHub page, click on Code > Download Zip.

_*Note: if you clone the theme, git will treat it as a submodule, which can cause problems when versioning your website, since it automatically is treated as a "hidden" file and overlooked. If that's the case, when attempting to deploy the website, you may get this error: unable to locate theme. For this reason, it can be simpler to just download the zip file._

2. Once the folder is downloaded, unzip it.

3. Then, in your main website directory create a new folder called **themes** and move the pelican-hyde subfolder folder inside.

4. In the peliconconf.py file, change this line to the new theme:

```
THEME = 'pelican-hyde'
```

5. As before, to see the changes, rerun the command `pelican content` and refresh the http://localhost:8000/ browser page.

# Modify the Theme

## Add a Journal Icon

Choose an image file (can be anything!) and add it to your images folder.

On the Config page, add the following line:

```
PROFILE_IMAGE = "capybara.png" 
```

## Add a Description
Add this additional line, just underneath the first:

```
BIO = "A journal about Capybara Life."
```

## Add an About Page
Navigate to the content > pages folder.
Create a new file called about.md, and paste the following contents into the file:

```
Title: About
slug: about
Authors: capybara
Date: 08-11-2025
Summary: Description of the Capybara Life Journal 

All capybara’s, all the time.
```

## Add a Second Article
Pelican distinguishes between regular **pages**, like the About page we just created, and date-specific **posts**, like journal articles or news stories.

Let's create a second post.

Navigate to the content > posts folder, and paste the following content:

```
Title: Life in the Slow Lane
Category: Issue 2
Date: 2019-10-20 11:20
Author: capybara
Tags: leisure, health 

Capybara's are known for their calm and relaxing demeanor, as captured in their characteristic sleepy expression.
```

## Add a Menu

Now, let's add a navigation menu.

In Pelican, you can use the Config settings to automatically add pages or categories to your website menu.

Alternatively, you can customize the menu and add your own titles and url.

For our Capybara Journal, we've sorted our articles into issues using the metadata field category. We can automatically add these categories to the menu using DISPLAY_PAGES_ON_MENU Config setting. However, we'd also like to control the order of the menu items and place the issues after the about.md page. For that, we need to hard code the menu. So, let's do that.


On the Config page, add the following lines:

```
# Save pages at the top level instead of /pages/
PAGE_URL = '{slug}.html'
PAGE_SAVE_AS = '{slug}.html'

TAG_URL = '/tag/{slug}.html'
TAG_SAVE_AS = 'tag/{slug}.html'

# Menu
DISPLAY_PAGES_ON_MENU = False
DISPLAY_CATEGORIES_ON_MENU = False

MENUITEMS = [
    ("Home", SITEURL + "/"),
    ("About", SITEURL + "/about.html"),
    ("Issue 1", SITEURL + "/category/issue-1.html"),
    ("Issue 2", SITEURL + "/category/issue-2.html"),
    ("Tags", SITEURL + "/tags.html"),
]
```
_Note: In Pelican, menuitems is an order list or tuple, which contains a title and a URL. In this case, we have concatenated the SITEURL to the page name. Notice that we're linking to about.html, not about.md. This is because when Pelican generates the site (using the pelican content command), the markdown files are transformed into html and placed in the output folder._

# Add Social Media Icons

The sidebar template (sidebar.html) automatically generates a social media contact list, using info from the Config file.

On the Config page, fill in the social widget with this content:
```
# Social widget 

SOCIAL = ( 
("email", "capybarajourno@gmail.com"), 
("github", "https://github.com/cmiya"), 
("bluesky", "https://bsky.app/"), 
("linkedin", "https://www.linkedin.com/"),
)
```

Uh oh! The links work, but currently there is nothing to click on. Let's use the Font Awesome icon library to grab social media icons.

_For more Font Awesome tips, see: [https://fontawesome.com/v4/get-started/](https://fontawesome.com/v4/get-started/)._

1. Navigate to the pelican-hyde > templates folder, and open the file **base.html**. This is the blueprint template for your website pages, which you can add content to and customize using the child templates.

2. In the head section of base.html, add the following link to the Font Awesome 4.7’s library of icons: 

```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.0.0/css/all.min.css">
```

3. Next, open the child template **sidebar.html**. Find the nav class “sidebar-social”, and copy and paste the following lines to replace the original code:

```
		<nav class="sidebar-social">
			{% for name, link in SOCIAL %}
			  {% if name == 'email' %}
				<a class="sidebar-social-item" href="mailto:{{ link }}"><i class="fa-solid fa-envelope"></i></a>
			  {% elif key in ACADEMICON_KEYS %}
				<a class="sidebar-social-item" href="{{ link }}" target="_blank" rel="me noopener"><i class="ai ai-{{ key }}"></i></a>
			  {% else %}
				{# Brands like github / tiktok / bluesky #}
				<a class="sidebar-social-item" href="{{ link }}" target="_blank" rel="me noopener">
				  <i class="fa-brands fa-{{ name }}"></i>
				</a>
			  {% endif %}
			{% endfor %}
		  </nav>
```

4. We’re done! To see your changes, in Terminal run **pelican content** and refresh http://localhost:8000/.

