### What is Markdown?
- Markdown is a lightweight coding language used to format plaintext documents - like simple HTML for bloggers!
- For example: here is an ordered list in HTML:
```
<ul>
<li>apples</li>
<li>bananas</li>
<li>oranges</li>
</ul>
```
- The same ordered list written in Markdown:
```
- apples
- bananas
- oranges
```

- You can embed HTML and CSS stylesheets directly in your Markdown file to add div tags and styling.
- When the website is generated, the Markdown files are converted into HTML.

*For more tips, check out this [Markdown Cheatsheet](https://www.markdownguide.org/cheat-sheet)*

## Pages vs Posts
 * **Posts:** pages with an associated date, such as journal articles, blog posts, or news stories.
 * **Pages:** pages that are not temporal, such as the About, Contact Us, or Submissions page.

**Location:** Posts and Pages are stored in separate subdirectories within the Content folder.

## Markdown Frontmatter aka Metadata
- The Markdown 'front matter' is where the metadata content - or data about the page - lives. For instance, a journal article might have associated information about the authors, publication date, or issue number.
- The frontmatter is located at the top of a Markdown page. The metadata category name (like a variable) is written *before the colon*, while the value comes after.
- These categories are fully customizable. For example, below we have created new categories for Citation and Issue.

```
Title: Introduction: Digital Dilemmas
Slug: intro-issue2
Date: 2025-12-03 10:20
Issue: Issue 2
Citation: Nelson, Grade, Amelia Flynn, and Joe Sutherland. "Editorial." Digital Dilemmas, special issue of Ctrl-Alt-DH, no. 2 (2025).
Tags: ethics, technology, digital culture, editorial
Authors: Grace Nelson, Amelia Flynn, Joe Sutherland
Summary: Editorial for the Issue 2 of CTRL-ALT-DH: Digital Dilemmas.
```

### Special Metadata Categories
- Certain metadata categories have special meaning in Pelican.

1. **Slug:** the string of URL text after the domain name, used to identify an individual page.
- In Pelican, the default slug is the title, but you can specify an alternate, more user-friendly name by specifying a slug.
```
Title: Introduction: Digital Dilemmas
Slug: intro-issue2
```

2. **URL:**

3. **Tags:** 

```
```

4. **Category:**
- Unless the 



- Templates are combined with Markdown pages (.md files).
- You can use {{ }} to print metadata or content from a page or post (e.g. title, authors, date, etc.)
- In Jinja, double curly brackets are used to *print the value* of the *variable* inside the brackets. As you'll see, the metadata categories and content are basically values, whose contents are printed using the double-bracket syntax.

## Metadata
- To add article metadata, use the syntax {{ article.metadata.metadata_category }}, making sure to swap metadata_category with the actual category name.
- Note: you can embed print statements within HMTL.
- For example, here's how to print the value of the metadata category bio:
```
<div class="bio"><h3>Author Biography:</h3> <p>{{ article.metadata.bio }}</p></div>
```

## Content
- In Markdown files, the written content is everything below the space after the metadata.
- To add article content to your template, use this syntax:
```
{{ article.content }}
```