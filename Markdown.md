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

1. **Slug:** the string of URL text after the domain name, used to identify an individual page. In Pelican, the default slug is the title, but you can specify an alternate, more user-friendly name by specifying a slug.
```
Title: Introduction: Digital Dilemmas
Slug: intro-issue2
```

2. **URL:** specifies the location of the 

```
Title: Welcome to CTRL+ALT+DH!
URL: /
status: hidden
save_as: index.html
```

3. **Tags:** subject tags can be useful to make content more findable.

4. **Category:** specifies subcategories within pages and posts.
- For example, both the About Us, Team, and Contact pages might be sorted under the category About.
- In Pelican, categories automatically set as Menu headings, unless you turn this option off (see: [[Pelican Config|Pelican Config]] wiki).
- Categories can be particularly helpful when structuring more complex menus, with subheadings.


# Markdown Content
- In Markdown files, the written content is everything below the space after the metadata.
- You can use Markdown syntax to format the text document: add basic styling to the font (bold, italics), add headings, lists, tables, URLs, and images.
- You can also embed HTML and CSS stylesheets directly into your Markdown page, which allows you to add HTML tags and more complex styling.

*Learn How to [[Add Markdown Frontmatter and Content to a Template|Templates#dynamically-adding-markdown-metadata-and-content]]*
