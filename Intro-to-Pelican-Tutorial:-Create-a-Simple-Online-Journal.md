_Learn the basics of creating a simple online journal with the Pelican static site generation using this step-by-step tutorial. This lesson was created for the Digital Pedagogy Institute 2025 workshop._

# Install Pelican

_For detailed installation instructions, see: [https://docs.getpelican.com/en/latest/quickstart.html](https://docs.getpelican.com/en/latest/quickstart.html)._

1. Open Terminal

```
python -m pip install "pelican[markdown]" 
```

2. Create a folder for your journal

```
mkdir -p ~/desktop/my-journal 
cd ~/desktop/my-journal 
```

3. Create your first project
Run the following command to create a skeleton version of your site. 
```
pelican-quickstart 
```
Answer the questions about your site (e.g. title), accordingly.

4. Create your first journal article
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

5. Generate your site
In terminal, run the following command:
```
pelican content
```

6. Preview your site
In terminal, open a second tab and run following command:
```
pelican --listen 
```
Open a browser (e.g. Firefox or Chrome), and navigate to: **http://localhost:8000/**
If all is well, you should see your new website!

