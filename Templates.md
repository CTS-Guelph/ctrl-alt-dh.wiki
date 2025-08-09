# What are templates?
- Templates are **HTML pages** that control how the page content appears.
- You can create custom templates for different types of pages. For example, the CTRL+ALT+DH journal website has special templates for journal articles, news articles, and regular web pages.
- You can also combine multiple templates into one.

### Location:
- Templates are located in the **theme directory** in a *subdirectory* called **templates.**
- For example, CTRL+ALT+DH's template files are in custom_theme > templates
<img width="194" height="186" alt="Screenshot 2025-08-09 at 4 47 25 PM" src="https://github.com/user-attachments/assets/e372a7d9-47f9-4f71-9195-ce25983d1ea5" />


## Jinja
- Jinja (now Jinja2) is a templating language used by Pelican to combine different components into a single page.
- There are different templating languages (e.g. Jekyll uses Liquid).
- The benefit of Jinja is that it's closely integrated with Python and offers a great deal of flexibility compared to Liquid. You can even execute full Python expressions!

_To learn more about creating Jinja templates, see: [Jinja Documentation](https://jinja.palletsprojects.com/en/stable/templates/) and [Primer on Jinja Templating](https://realpython.com/primer-on-jinja-templating/)._

## Templating Hierarchy
**1. Parent Template:**
- The blueprint or skeleton of a webpage, which will be filled with content from the child.
- In the default Pelican theme, base.html is the standard parent template.
- But a parent template can be _any template_ that another template builds upon or inserts information into using extends, includes, or block tags.

**2. Child Template:**
- Takes the parent template (like a blueprint for the webpage) and fills in and customizes the content.

# Types of Tags:

## Extends Tags
- Place an {% extends %} tag at the top of a child template to indicate its parent.
- Make sure the title of the parent html make is in quotation marks.
- The webpage will now by default include all the content in the parent template (e.g. header and footer) _plus_ additional content specified in the child template.

For example, the first line of the child template page.html is:
```
{% extends "base.html" %}
```

## Block Tags
- Use {% block %} tags in _both_ the parent and child templates to indicate content that can be swapped out.

_Note: Unlike extends tags, block tags need both an **opening and closing tag**._

- For example, in base.html the empty {% block content %}{% endblock %} opening and closing tags indicate where information from the child templates can be added.


For example, the parent template base.html contains these empty tags:
```
{% block content %}
{% endblock %}
```
- In the child template, these tags will be filled with additional information.
- For example, the child template page.html has filled this block with additional information:
```
{% block content %}
  <section id="content" class="body">
    <h1 class="entry-title">{{ page.title }}</h1>
    {% import 'translations.html' as translations with context %}
    {{ translations.translations_for(page) }}
    {{ page.content }}
  </section>
{% endblock %}
```

## Include Tags
- You can also use {% include %} tags to add template within a template.
- For instance, the template article.html includes additional templates for the article info and citation information.
```
<div class="entry-content">
  {% include 'article_infos.html' %}
  {% include 'article_citation.html' %}
  {{ article.content }}
</div>
```
# Dynamically Adding Markdown Metadata and Content
- Templates are combined with Markdown pages (.md files).
- In Jinja, double curly brackets {{ }} are used to *print the value* of the *variable* inside the brackets.
- As discussed in the [[Markdown wiki|Markdown]], a Markdown page is comprised of frontmatter + content. Jinja treats these metadata categories and content like variables, and using the double-bracket syntax you can automatically select and add their contents to an HTML template.

## Adding Metadata
- To add article metadata, use this syntax, making sure to swap metadata_category with the actual category name:
```
{{ article.metadata.metadata_category }}
```
You can also embed print statements directly within HMTL. For example, here's how to print the value of the metadata category bio:
```
<div class="bio"><h3>Author Biography:</h3> <p>{{ article.metadata.bio }}</p></div>
```

## Adding Markdown Content
- To add article content to your template, use this syntax:
```
{{ article.content }}
```