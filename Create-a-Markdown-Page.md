# Instructions
Choose a past assignment -- essay, blog, or creative work (zine, poem, short story, video essay, text-based game, podcast, or other multimedia work) -- and encode as a Markdown page. Creative works must include an artist statement (2-3 paragraphs), which explains and contextualizes your creative process using key concepts and readings from class.​

### Skill Level: Beginner

## 1. Open Dillinger

Dillinger is a free, browser-based tool for creating and previewing Markdown documents. You can also export your work as a Markdown or HTML file and (if you like!) incorporate it into a static website.

* Open [Dillinger](https://dillinger.io/) and explore the tool.

## 2. Create content

* Copy and paste your text into the window.

## 3. Start styling!

* Add headers:
```
# This is a larger header
## This is a medium header
### This is a small header
```

* Add links:
```
[title](https://www.example.com)
```

* Add an image:
```
![alt text](image.jpg)
```

## 4. Add footnotes:
* Embed a numbered reference note into your text.
* At the bottom of the page, add your citation. Make sure the numbers match!

```
Here's a simple footnote.[^1]

[^1]: Insert citation here.
```

## 5. Enter frontmatter

The Markdown 'front matter' is where the metadata content - or data about the page - lives. For instance, a journal article might have associated information about the authors, publication date, or issue number.

_Note: The frontmatter is like a set of guidelines for organizing and structuring the webpage. Once the website has been compiled, the frontmatter text (as written) will normally be invisible to the website visitors._

* Add your front matter to the top of your Markdown page.
* Spaces matter! Make sure each metadata entry is a single line with no spaces in between. Add a space _after_ the frontmatter; this indicates that everything after should be treated as the primary, written content.

```
title: Creating an Online Journal with Pelican
authors: Chelsea Miya
date: 08-14-2025
category: abstract
tags: minimal computing, publishing, digital humanities
template: base.html
```