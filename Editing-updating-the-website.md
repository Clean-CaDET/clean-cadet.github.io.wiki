Beside pushing changes on repository, website can be edited/updated by editing appropriate files via GitHub's UI.

In the lines below, the description of how the certain things can be edited/updated will is shown.

## HTMLs

List of HTML pages and content of the website they generate:

* `index.html` - Homepage
* `project.html` - Project
* `blog.html` - Homepage of the Blog
* `about.html` - About Us
* `contact.html` - Contact

All `.html` files **must** have certain layout. All available layouts are in `_layouts` folder.

Head of all pages is `_includes/head.html`. Header (logo and menu) of all pages is `_includes/header.html`. Footer of all pages is `_includes/footer.html`. 

## Blog

Adding of the new blog posts in the Blog is done by creating the new markdown file in `_posts` directory. File **must** have `post` layout. Some examples of the blog posts can be found [here](https://github.com/ndrewtl/airspace-jekyll/tree/master/_posts). When creating new file, follow the following naming convention:
```
<year>-<month>-<day>-<title>.md
```

## Images

All images **must** go in `img` folder. If adding multiple images for the same topic, please create appropriate sub-folder.

## Team members

Data about team members are in `_data/people.yml`. 

## CSS

Main CSS file for the website is `css/airspace.css`.