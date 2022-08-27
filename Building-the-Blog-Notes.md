# Some Discovery

## Likely candidate packages for dev container

- git
- hugo
- dart-sass
- tree
- htop
- tmux
- bash-completion
- the\_silver\_searcher

```sh
yes | pacman -S git hugo dart-sass tree htop tmux bash-completion the_silver_searcher
```

### maybe these...

- openssh
- ed
- neovim

pacman -Syy

```sh
yes | pacman -S openssh ed neovim
```

# Some Considerations

- Design for Hackers
- Hugo
  - Bulma
     - Get bare minimum layout up and running

__Question:__ Do I need a layout with hugo to start?
__Answer:__ Yes, but you need layout files, not a theme

__Statement:__ Looks like Hugo needs to have a theme in order to have a layout.
__Response:__ Not true, you can put layouts in the layout directory

__Statement:__ Looks like it's easy to create a theme for Hugo though.
__Response:__ Maybe later

__Question:__ What about webpack?
__Answer:__ Looked into it. I can probably get what I need from Hugo for CSS and JS for now. May look into Vite later since the point of Hugo is performance builds.

__Steps under consideration:__

1. Create a hugo site
1. Create a hugo theme
1. At some point bring in Bulma
   - If using Hugo pipes, where does Bulma live?
     - Git sub-module?
       - You have to manage a sub-module
       - You get sub-module info stored with the main repo, but you have to pull down the sub-module either separately, or with a flag.
     - `npm` package?
       - you now have a ton of javascript and node based dependencies that support npm
       - you now have a `node_modules` directory
       - javascript creep
   - How to build a custom CSS file with `dart-sass` and Hugo pipes?

# Workflow

- Start container

  ```sh
  docker run -it --rm --init \
             -v "$(pwd)":/blog \
             -w /blog  --name hugo \
             -p 1313:1313 \
             hugoblog
  ```

- Start server

  ```sh
  hugo server -D --bind "0.0.0.0"
  ```

- Edit files on host

# Creating the blog

__List of steps:__

- Create the site

  ```sh
  hugo new site blitblog
  cd blitblog
  ```

- Init git

  ```sh
  git init
  git config user.name "blitterated"
  git config user.email "blitterated@protonmail.com"
  git add *
  git commit -m "Initial commit"
  ```

- Add `.gitignore`

  ```sh
  cat <<-"EOF" > .gitignore
  # Ignore .DS_store file on Mac
  .DS_Store

  # Ignore vim swap files
  *.swo
  *.swp
  EOF
  ```
  
  ```sh
  git add .gitignore
  git commit -m "Added .gitignore"
  ```
- Add README.md with instructions to build and run

- Ran through [CloudCannon tutorial](https://cloudcannon.com/community/learn/hugo-tutorial/getting-started/) to get better acquainted with the folder structure, layouts, partials, content, shortcodes,  and data files

- Add an index page with a hero image, `layouts/index.html` based on previous Bulma homepages.

- Breakout the layout and partials
  - layouts/_default/baseof.html
  - layouts/partials/aside.html
  - layouts/partials/footer.html
  - layouts/partials/head-section.html
  - layouts/partials/hero.html
  - layouts/partials/nav.html

- Add a boing ball logo for the hero partial
  - [Netlify tutorial](https://hugo-mini-course.netlify.app/sections/optimizing/images/)

- Add Bulma as a git sub-module.

- Configure Hugo pipes to build Bulma. This is done in `layouts/partials/head-section.html`.

- Got the hero banner working in `head-section.html` like in `hero.html`.
  - [Different ways to get an image as page resource in Hugo](https://www.markusantonwolf.com/blog/guide-for-different-ways-to-access-your-image-resources/)

- create layouts for `single.html` and `list.html`

- Chose git sub-modules over npm/yarn for now. I want to deal with as little of the javascript ecosystem as possible.

- Pull in Bulma and build with hugo pipes

- create an archetype for blog post front matter: `archetypes/blog.md`



TODO:

- Create Blog and Blit sections
  - layouts too?

- add some blog posts to `content/blog/`
  - something separate for `blits`?

- Term and Taxonomy pages in `_default` layout

- cards for index page based on Taxonomies

- Do leaf page bundles work for blog articles under the content/blog section folder?


# Docker/Hugo workflow pain points

* Have to navigate to the right folder before starting the container

* Have to always start with:

  ```sh
  docker run -it --rm --init \
             -v "$(pwd)":/blog \
             -w /blog  --name hugo \
             -p 1313:1313 \
             hugoblog
  ```

  And then

  ```sh
  hugo server -D --bind "0.0.0.0"
  ```

* Editing takes place in a local IDE or terminal session. If I need to run a hugo command, I need to:

  * Switch to the Docker terminal session
  * `Ctrl-c` to stop the hugo server
  * run the hugo command I need
  * Start the hugo server again
  * Switch back to my host terminal session

* While hugo's server states that it's `Watching for changes in /blog/{archetypes,assets,content,data,layouts,static}`, it doesn't detect changes if you create a folder that doesn't currently exist when the server was started. I've seen this with both `data/` and `assets/`.

# Tutorials

- [Cloud Cannon - Getting Started with Hugo](https://cloudcannon.com/community/learn/hugo-tutorial/getting-started/)
- [freeCodeCamp - How to Create Your First Hugo Blog: a Practical Guide](https://www.freecodecamp.org/news/your-first-hugo-blog-a-practical-guide/)

## CloudCannon Tutorial Notes

[Hugo structure overview](https://cloudcannon.com/community/learn/hugo-tutorial/getting-started/)

- __archetypes:__ this is where you create default front matter for content. Front matter is a way to set metadata for a page but more on this later.
- __config.toml:__ default configuration for your project goes here. YAML and JSON are also supported if you prefer.
- __assets__ (not a default folder): anything that requires processing by Hugo Pipes (such as SCSS or images) lives here.
- __content:__ all your content (generally markdown) for pages lives here.
- __data:__ supplemental data files live, acting as a surrogate “database”.
- __layouts:__ all page templates for your content folder live here.
  - __partials:__ reusable section templates for layouts. [See here](https://cloudcannon.com/community/learn/hugo-tutorial/hugo-partials/).
  - __shortcodes:__ reusable templates for content pages. Generally this is where you put custom html for content pages. [See here](https://cloudcannon.com/community/learn/hugo-tutorial/page-bundles-and-shortcodes/)
- __static:__ contains all your assets that don’t need processing. Hugo will simply copy any files here to your built site without touching them.
- __themes:__ any themes you’re using can be added here.

[Recognized layout names](https://cloudcannon.com/community/learn/hugo-tutorial/layouts-in-hugo/)

- __baseof.html__ - the base template for a site or section of a site.
- __list.html__ - the template used to list content in a section of your site (e.g., /posts)
- __single.html__ - the template used to display a single page (e.g., posts/first-post)

[Directory names](https://cloudcannon.com/community/learn/hugo-tutorial/layouts-in-hugo/)

The first and most important folder in `layouts` is `_default`. This is where the final fallback layouts live for your content. Typical examples of pages here are `_default/baseof.html` and `_default/single.html` - the base template for all pages, and a base template for all single display pages.

The name of the folder in which your other layouts live is also important for Hugo. The name you choose will be the `type` that Hugo assigns it, and it should typically match the names for your content.

Example:

`content/blog/my-first-post.md` → `layouts/blog/single.html`

[assets, resources, static, pipes](https://cloudcannon.com/community/learn/hugo-tutorial/layouts-in-hugo/)

- __assets folder__ - where you put any assets you want Hugo to process (SCSS and images are common examples).
- __resources folder__ - created by Hugo to cache processed assets. Don’t worry about this folder (in fact, if you have.gitignore file, you might want to add resources as an entry).
- __static folder__ - where you put any assets that you don’t want to process (e.g., JS, CSS, images you’ve already optimized or don’t need to touch).
- __Hugo Pipes__ - how Hugo does extra things during a site build, e.g. for processing SCSS, image and JavaScript optimization.


## Other notes

* Index page is made up of
  * `layouts/_default/baseof.html`
  * `layouts/index.html`
  * `content/_index.md`: content and frontmatter
* Main blog section listing page is made up of
  * `layouts/blog/list.html` or fallback to `layouts/_default/list.html`
  * `layouts/blog/_index.md` or fallback to `layouts/_default/_index.md`
  * `content/blog/_index.md` or fallback to `content/_index.md`: content and frontmatter


## Issues

### Front matter in partials with hero banner

Hero banner is kept in `assets/` to be used on multiple pages.

The file name is specified `content/_index.md` for the home page.

```text
---
title: Home
image:
   hero: audio-vaporwave-cathedrals.png
   thumb:
---
```

In `layouts/partials/head-section.html`, using a string to specify the filename works fine. Trying get the filename from frontmatter does not. It comes up as empty string.

```text
{{ $heroFileName := .Params.image.hero }}
<meta name="heroFileName" value="{{ $heroFileName }}">
<meta name="heroFileName2" value="{{ .Params.image.hero }}">
{{/* $heroBanner := resources.Get ($heroFileName) */}}
{{ $heroBanner := resources.Get "audio-vaporwave-cathedrals.png" }}
```

The `meta` tags wind up looking like this in the html source.

```html
<meta name="heroFileName" value="">
<meta name="heroFileName2" value="">
```

But `layouts/index.html` will get a value and display it.

```text
.Params.image.hero: {{ .Params.image.hero }}
```

It displays this.

```text
.Params.image.hero: audio-vaporwave-cathedrals.png
```

If we enable the `$heroBanner := resources.Get ($heroFileName)` line, it will fail with an error.

```text
 failed to render pages: render of "home" failed: "/blog/layouts/_default/baseof.html:4:5": execute of template failed at <partial "head-section.html">: error calling partial: "/blog/layouts/partials/head-section.html:9:29": execute of template failed at <resources.Get>: error calling Get: dirs not supported resource types: &{0xc00057ef90 0xc000279e00}
```

It turns out you have to pass in the current context explicitly to the partial.

Currently, `layouts/_default/baseof.html` loads the head partial like this:

```html
<head>
  {{ partial "head-section.html" }}
</head>
```

We can change that to pass in the context of the current page.

```html
<head>
  {{ partial "head-section.html" . }}
</head>
```

And then it will work without any errors.

```html
<meta name="heroFileName" value="audio-vaporwave-cathedrals.png">
<meta name="heroFileName2" value="audio-vaporwave-cathedrals.png">
```

Good explanation [here](https://www.mikedane.com/static-site-generators/hugo/partial-templates/)

> Accessing Front Matter in Partials
>
> In Hugo you can define variables for your content pages in the form or front matter. You can then access those front matter parameters inside layouts in the layout’s folder. But you can also access those front matter parameters in your partials.
>
> If you want to use front matter parameters or other variables in a partial you have to pass them into the partial. Basically you’re giving the partial information that it can use.
>
> In a hugo layout we can access the front matter page parameters using a dot (.) with Params after it. This dot represents the scope of all values associated with the given page. Params represents the front matter of the page. In order to access the front matter parameters in our partials we can simply pass in the scope of the page (represented by the dot) like this.
>
>     {{ include “partial-name.html” . }}
>
> Once we do that we can then access page parameters inside our partial. Taking the header partial used above we could add in certain elements. Like the title of the current blog post and the author.
>
>     <header>
>            <h1>Mike's Travel Blog</h1>
>            <h2> {{ .Title }} </h2>
>            <hr>
> 	  Written By : {{ .Params.author }}
>     </header>