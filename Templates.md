## Located:
- Subdirectory: theme_name > templates

## What are templates?
- Page templates are design layouts that control how the page content appears.
- You can create custom templates for different types of pages. For example, the CTRL+ALT+DH journal website has special templates for journal articles, news articles, and regular web pages.
- You can also combine multiple templates into one.

## Jinja
- Jinja is a templating language used to combine different components into a single page.

## Templating Hierarchy
1. Parent Template:
- base.html is a parent template, which child templates can build upon and customize.
2. Child Template:
- extends 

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
For example, the child template page.html has filled this block with additional information:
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
- Combine 
**Syntax:** curly brackets + percentage + include + .html file + percentage + curly brackets
- {% include filename.html  %}

## Markdown
- Layouts are combined with Markdown pages (.md files).
- This is where the page content will appear.

**Syntax:**
- {{ article.content }}


