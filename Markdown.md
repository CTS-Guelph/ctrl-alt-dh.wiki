## What is Markdown?
*For more tips, see the [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet)*

- Markdown is a lightweight coding language used to format plaintext documents - like simple HTML for bloggers!
- For example, here is an ordered list written in HTML.
```
<ul>
<li>apples</li>
<li>bananas</li>
<li>oranges</li>
</ul>
```
- Here is the same ordered list written in Markdown. As you can see, it is much simpler.
```
- apples
- bananas
- oranges
```
- When Pelican generates the static site, the Markdown files are converted into HTML.

![alt](https://mdg.imgix.net/assets/images/markdown-flowchart.png?auto=format&fit=clip&q=40&w=1080)

*Image source: [https://www.markdownguide.org/getting-started/](https://www.markdownguide.org/getting-started/)*

## Pages vs Posts
 * **Posts:** pages with an associated date, such as journal articles, blog posts, or news stories.
 * **Pages:** pages that are not temporal, such as the About, Contact Us, or Submissions page.

### Location:
- Posts and Pages are located in the **content directory** in separate *subdirectories* called **Pages** and **Posts**.

<img width="166" height="137" alt="Screenshot 2025-08-09 at 3 22 51 PM" src="https://github.com/user-attachments/assets/8b55da52-d9e7-47a0-bd01-1c4fd159952e" />


# Markdown Frontmatter aka Metadata
- The Markdown 'front matter' is where the metadata content - or data about the page - lives. For instance, a journal article might have associated information about the authors, publication date, or issue number.
- The frontmatter is located at the top of a Markdown page.
- The metadata category name (like a variable) is written *before the colon*, while the value comes after. Multiple values can be separated by commas or semicolons.
- Metadata categories are fully customizable. For example, below we have created new categories for Citation and Issue.

```
Title: Introduction: Digital Waste
Slug: intro-issue5
Date: 2030-12-03
Issue: Issue 9
Citation: McAllister, Avery, Jordan Tremblay, and Simone Cardinal. "Editorial." Digital Waste, special issue of Ctrl-Alt-DH, no. 9 (2030).
Tags: identity, technology, digital culture, editorial
Authors: Avery McAllister, Jordan Tremblay, Simone Cardinal
Summary: Editorial for the Issue 9 of CTRL-ALT-DH: Digital Waste.
```

## Special Metadata Categories
Certain metadata categories have special meaning in Pelican.

1. **Template:** specifies the template used to generate the final webpage from the Markdown file. By default, For example, if you designed a custom splash page for the home page, you can specify 
- By default, Pelican renders articles (posts) using article.html template and pages using page.html.
- However, you can specify a custom template using the Template metadata setting. For example, often websites include a "splash page," which is a flashier design used to grab the visitor's attention. If you wanted to specify this custom template design for the welcome page, you can specify that using the template setting.
```
Title: Welcome to CTRL+ALT+DH!
template: splash.html
```

2. **Slug:** the string of URL text after the domain name, used to identify an individual page.
- In Pelican, the default slug is the title, but you can override this setting with a custom, more readable one by defining a slug.
```
Title: Issue 2 Introduction: Digital Waste
Slug: intro-issue2
```

3. **URL:** controls how users navigate the website, specifically by setting the URL path relative to the site root.
- In the example below, the Welcome page is set at the home page, which appears at the root of the site.
```
Title: Welcome to CTRL+ALT+DH!
template: splash.html
URL: /
```
4. **save_as**: controls how the file is saved when Pelican generates the final HTML pages in the output folder.
- In the same example, the Welcome page is written as output/index.html.

```
Title: Welcome to CTRL+ALT+DH!
template: splash.html
URL: /
save_as: index.html
```
5. **status: hidden**: hides the page from menus and feeds.
- For example, if you do not want the welcome page to show up as a separate menu category, you can set the status as hidden.

```
Title: Welcome to CTRL+ALT+DH!
template: splash.html
URL: /
save_as: index.html
status: hidden
```

5. **Tags:** keywords can be added to pages to make the content more findable.
- Pelican can automatically generate individual HTML pages for each tag, using the TAGS_SAVE_AS setting in the pelicanconf.py config file. 

6. **Category:** groups pages and posts together under additional categories.
- For example, the About Us, Team, and Contact pages can be grouped under the About category.
- Pelican can automatically set categories as Menu headings, using the DISPLAY_CATEGORIES_ON_MENU setting in the pelicanconf.py config file.

7. **Date:** used to organize and categorize posts.
*Note: While Pelican does not have have built-in functionality for scheduling posts, some users have found workarounds (For possible solutions, see: [This is a Scheduled Post](https://blog.ohheybrian.com/2024/03/this-is-a-scheduled-post/).

# Markdown Content
- The bulk of your Markdown file will be the actual written content of the page or post.
- In Markdown, everything below the space after the frontmatter is treated as the main content.
- You can use Markdown syntax to format the text document: add basic styling to the font (bold, italics), add headings, lists, tables, URLs, and images.
- You can also embed HTML and CSS stylesheets directly into your Markdown page, which allows you to add HTML tags and more complex styling.

*Learn How to [[Add Markdown Frontmatter and Content to a Template|Templates#dynamically-adding-markdown-metadata-and-content]]*
