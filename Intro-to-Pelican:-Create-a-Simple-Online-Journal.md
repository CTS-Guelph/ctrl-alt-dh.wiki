Learn the basics of creating a simple online journal with the Pelican static site generator using this step-by-step tutorial. In this lesson, we will walk-through how to 1) create a project, 2) customize the theme, and 3) add content including a sidebar menu, icon, and social media links.

_This tutorial was created for the Digital Pedagogy Institute 2025._

### Skill Level: Advanced

<img width="700" alt="Screenshot 2025-08-12 at 4 39 11 PM" src="https://github.com/user-attachments/assets/bb0726ca-62fd-4757-b2d8-ca349309519d" />


# Install Pelican

_For detailed installation instructions, see: [https://docs.getpelican.com/en/latest/quickstart.html](https://docs.getpelican.com/en/latest/quickstart.html)._

# Install Visual Studio Code
[https://code.visualstudio.com/download](https://code.visualstudio.com/download)

**1. Open Terminal/Command Line**

- To install Pelican, run the following command by copying and pasting the code below and then hitting enter:
```
python -m pip install "pelican[markdown]" 
```

**2. Create a folder for your journal**

- Next, run the following commands to create a folder for your website project:
```
mkdir -p ~/desktop/my-journal 
cd ~/desktop/my-journal 
```

**3. Create your first project**

* a) Run the following command to create a skeleton version of your site. 
```
pelican-quickstart 
```
* b) Answer the questions about your site (e.g. title), accordingly.

**4. Create your first journal article**

* a) Open the project folder in Visual Studio Code.
* b) In the folder content, create three subfolders: articles, pages, and images.
* c) In content > articles, create a new document titled **my-first-article.md** 
* d) Copy and paste the following info into the document, and then save the file.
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

* In Terminal/Command Line, run the following command:

```
pelican content
```

**6. Preview your site**

* a) In Terminal/Command Line, **open a separate second tab** and run following command:

```
pelican --listen 
```
* b) Open a browser (e.g. Firefox or Chrome), and navigate to: **http://localhost:8000/**

If all is well, you should see your new website!

# Customize Theme

## Switch Default Themes

Pelican has two default themes: simple and notmyidea.
If you would like to customize these themes, you can download the source code via GitHub here: [Pelican's Default Themes](https://github.com/getpelican/pelican/tree/main/pelican/themes).

You can change themes using the peliconconf.py file settings. 

1. Try it! Add this line to your **Config file** (pelicanconf.py).

```
THEME = 'notmyidea'
```
2. To see the changes, in Terminal/Command Line rerun the command `pelican content` and refresh the http://localhost:8000/ browser page.

## Download a custom theme

There is a community-run repository of custom themes, which you can find here: [Pelican Themes](https://github.com/getpelican/pelican-themes).

1. Download the custom Hyde theme: [https://github.com/jvanz/pelican-hyde](https://github.com/jvanz/pelican-hyde).
On the GitHub page, click on **Code > Download Zip**.

_*Note: if you clone the theme, git will treat it as a submodule, which can cause problems when versioning your website, since it automatically is treated as a "hidden" file and overlooked. If that's the case, when attempting to deploy the website, you may get this error: unable to locate theme. For this reason, it can be simpler to just download the zip file._

2. Once the folder is downloaded, **unzip it**.

3. Then, in your main website directory **create a new folder** called **themes** and move the pelican-hyde subfolder folder inside.

4. In the peliconconf.py file, **change this line** to the new theme:

```
THEME = 'themes/pelican-hyde-master'
```

5. As before, to see the changes, rerun the command `pelican content` and refresh the http://localhost:8000/ browser page.

# Add Content

## Add a Journal Icon

<img width="288" height="379" alt="Screenshot 2025-08-12 at 12 45 26 PM" src="https://github.com/user-attachments/assets/c46e2f41-84cb-4cac-b1d9-6e63b7bd75e5" />

Choose an image to use as a page icon and **add the file to your images folder**.

* On the Config page, add the following line:

```
PROFILE_IMAGE = "capybara.jpeg" 
```

## Add a Description

* Add this additional line, just underneath the first:

```
BIO = "A journal about Capybara Life."
```

## Add an About Page

1. Navigate to the **content > pages** folder.
2. Create a new file called **about.md**, and **paste the following contents** into the file:

```
Title: About
slug: about
Authors: capybara
Date: 08-11-2025
Summary: Description of the Capybara Life Journal 

All capybara’s, all the time.
```

## Add a Second Article
Pelican distinguishes between regular **pages**, like the About page we just created, and date-specific **articles**, like journal articles or news stories.

Let's create a second article.

1. Navigate to the content > articles folder.
2. Create a new file called **second-article.md**, and **paste the following contents** into the file:

```
Title: Life in the Slow Lane
Category: Issue 2
Date: 2019-10-20 11:20
Author: capybara
Tags: leisure, health 

Capybara's are known for their calm and relaxing demeanor, as captured in their characteristic sleepy expression.
```

## Add a Menu

<img width="316" height="518" alt="Screenshot 2025-08-12 at 12 39 34 PM" src="https://github.com/user-attachments/assets/a18db344-f80c-4023-a59c-343ed081fb9a" />


Now, let's add a navigation menu.

In Pelican, you can use the Config settings to automatically add pages or categories to your website menu.

Alternatively, you can customize the menu and add your own titles and url.

For our Capybara Journal, we've sorted our articles into issues using the metadata field category. We can automatically add these categories to the menu using DISPLAY_PAGES_ON_MENU Config setting. However, we'd also like to control the order of the menu items and place the issues after the about.md page. For that, we need to hard code the menu. So, let's do that.


* On the Config page, add the following lines:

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

## Add Social Media Icons

<img width="304" height="236" alt="Screenshot 2025-08-12 at 12 40 55 PM" src="https://github.com/user-attachments/assets/1b97b407-2c3a-48dc-af15-3fd622dcf62a" />


The sidebar template (sidebar.html) automatically generates a social media contact list, using info from the Config file.

* On the Config page, fill in the social widget with this content:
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

# Deploy Website on GitHub Pages

## Create a GitHub account + install GitHub Desktop

1. Create a GitHub Account: https://github.com/  
2. Install GitHub Desktop: https://github.com/apps/desktop 

## Update Config file

In the Config file, fill in the following content. Make sure to replace the username with your actual GitHub username, and check that the subdomain (in this example my-journal) matches the name of your main website folder.

```
SITEURL = "https://username.github.io/my-journal"
FEED_DOMAIN = SITEURL
RELATIVE_URLS = False

PATH = 'content'

```

## Ready Your Website for Git
First, you need to convert your main website folder into a Git Repository. This will give you new abilities: like saving the version history.

1. Open the Command Line/Terminal window, and if needed navigate to the main folder where you are storing your static website files.

2. Then, to initialize your Git Repository (convert a normal folder into a Git repo), run the following command:
```
git init
```
If successful, you should receive a message that says something like:
```
Initialized empty Git repository in /Users/cmiya/Documents/pelican-project
```

## Upload (“Push”) Website to GitHub

1. Open GitHub Desktop, and **sign in** with your **GitHub Account**. 

2. Then in GitHub Desktop, go to **File > Add Local Repository**. 

3. Then, add the **main folder** of your website. 

4. Once there, you’ll need to Commit the new content, which gets it ready to send to GitHub. 

* a) In the top left, **check off each list of changes**. 

* b) Then, in the bottom left, **add a title** (eg. First Commit). 

* c) Finally, **add a short description** of the new changes (e.g. New website to be hosted on GitHub). 

5. At the top right, click **Publish Repository**.

6. Next, **click Commit file(s) to main**.

<img width="400" alt="Screenshot 2025-08-12 at 12 22 04 PM" src="https://github.com/user-attachments/assets/089957fb-43d6-451b-833b-6c609a4e7018" />

7. Then, click **Push to origin**.

<img width="600" alt="Screenshot 2025-08-12 at 12 21 02 PM" src="https://github.com/user-attachments/assets/7dfa91d5-a11f-4424-9b31-509cf34f8b70" />


8. Once you’ve done that, you can click on this link to see your new website folder, which has been uploaded to GitHub.

<img width="600" alt="Screenshot 2025-08-12 at 12 20 26 PM" src="https://github.com/user-attachments/assets/7321e681-6d8b-4dc2-838e-b2b3bb94d53b" />

## Build and Host your Website Live

1. In GitHub, go to the **Settings** tab on your repository. 

* a) Click **Pages** under **Code and automation**. 

* b) Change **Source** under **Build and deployment** from Deploy from a branch to **GitHub Actions**.

<img width="353" height="162" alt="Screenshot 2025-08-12 at 12 24 56 PM" src="https://github.com/user-attachments/assets/e0a6cb40-089b-46d8-8f40-6ec7ee5cb511" />


2. Go to the Actions tab on your repository.

* a) Start a **New workflow** and click **Create Your Own**. 

* b) Copy and paste in the text below:

```
name: Deploy to GitHub Pages
on:
  push:
    branches: ["main"]
  workflow_dispatch:
jobs:
  deploy:
    uses: "getpelican/pelican/.github/workflows/github_pages.yml@main"
    permissions:
      contents: "read"
      pages: "write"
      id-token: "write"
    with:
      settings: "publishconf.py"
      requirements: "pelican[markdown]"
```

c) Name the file **pelican.yml**.

d) Then click **Commit changes**.

## Check that Website Was Successfully Deployed

Your website should automatically build and be hosted live. You can find the URL for your website, under Settings > Pages.

<img width="600" alt="Screenshot 2025-08-12 at 12 26 59 PM" src="https://github.com/user-attachments/assets/f4f9177b-8133-4bb4-8282-76fc7e0ad143" />
