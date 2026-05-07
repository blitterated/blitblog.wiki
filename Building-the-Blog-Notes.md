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

- create a blog section
  - create `content/blog/` folder
  - create `content/blog/_index.md` with no content and basic frontmatter

    ```yaml
    ---
    title: Blog
    image:
       hero: audio-vaporwave-towers.png
       thumb:
    ---
    ```

- figure out `hugo` command for adding new articles.
  - [hugo new](https://gohugo.io/commands/hugo_new/)
  - run in root of project
  - `hugo new blog/here-is-a-foo-bar-article-title.md`

- add a couple articles and render

- add dates to listing of articles
  - requires a custom `layouts/blog/list.html` page

- display article title and date from frontmatter on article page
  - requires a custom `layouts/blog/single.html` page

- display article title and date from frontmatter for pages listed on term page
  - all categories
  - all tags

- Special Taxonomy page for /tags. Layout use links with tag style. Needed a Term page so that Hugo wouldn't default to using Taxonomy.

- Added some content back to footer
  - using some of entypo's svg icons

- Added partial with "return to top of page" chevron link

- Single page layout for blog section. Needed to display article meta-data: date, title, tags, category


TODO:


- Create Blit section

- Add `<!--more-->` to articles for .Summary split.

- Switch Bulma from git sub-module to npm package
  - [What is the optimal way to implement Bulma?](https://discourse.gohugo.io/t/what-is-the-optimal-way-to-implement-bulma/17819/6)

- cards for index page based on Taxonomies

- fix burger menu in nav bar

- fix issue with h1 - h6 not having a `margin-top`. They appear as captions under images and code fences rather than setting off a new section.

- Do leaf page bundles work for blog articles under the content/blog section folder?

- Search
  * [lunrjs: Getting Started](https://lunrjs.com/guides/getting_started.html)
  * [Add search to Hugo static sites with Lunr](https://victoria.dev/blog/add-search-to-hugo-static-sites-with-lunr/)
  * [hugo: Search for your Hugo Website](https://gohugo.io/tools/search/)
  * [npm: hugo-lunr](https://www.npmjs.com/package/hugo-lunr)
  * [gist: grunt-hugo-lunrjs.md](https://gist.github.com/sebz/efddfc8fdcb6b480f567)

- Handle hero banner better than `head-section.html` and `hero.html` partials.
  - [Hero background image #1007](https://github.com/jgthms/bulma/issues/1007)
  - [Bulma Hero image](https://codepen.io/leonidboykov/pen/Edvvpm)

- Make sure all URLs in the footer have a page to land on.

- Make the footer pretty.

- Svbtle style kudos a la Dustin Curtis?
  - [UX: Why this timed-hover "like button"?](https://ux.stackexchange.com/questions/25615/why-this-timed-hover-like-button)
  - [GH: masukomi / kudos](https://github.com/masukomi/kudos)
  - [Dustin Curtis: Unkudo](https://dcurt.is/unkudo)


### Readdress from MiddleMan
- head section partial
  - Search Engine Optimization
  - Facebook Open Graph
  - Twitter
  - humans.txt
  - msapplication-Tile[Image|Color]
- aside partial
  - patreon
  - mailchip
  - atom/rss
- all of the footer partial






### Design and UI

- Design for Hackers

- Bulma and Hugo
  - [netlify: Bulma CSS](https://hugo-mini-course.netlify.app/sections/styling/bulma/)
  - [hugo: What is the optimal way to implement Bulma?](https://discourse.gohugo.io/t/what-is-the-optimal-way-to-implement-bulma/17819/4)

- Bulma
  - [Bulma Spacing](https://www.geeksforgeeks.org/bulma-spacing/)

- Layout examples
  - [Circuit Basics](https://www.circuitbasics.com/)
  - [Geek Pub](https://www.thegeekpub.com/)

- Term and Taxonomy pages in `_default` layout
  - Tags can be keywords
  - Categories should be a little higher level:
    - Software
    - Hardware
    - Electronics
    - Keyboards
    - Retro
    - Games
    - Audio... Computer Art... something something creative software
  - `taxonomy.html` is used to create pages listing the terms for each of the `[taxonomies]` defined in `config.toml`. By default it's just "categories" and "tags".
  - `term.hmtl` is used to create pages listing the pages associated with each taxonomy term
  - Categories will be listed at top in nav-bar
  
    ├── _default
    │   ├── baseof.html     base wrapper for all site pages
    │   ├── list.html       default page for listings
    │   ├── single.html     default page for showing a page that is not a list
    │   ├── taxonomy.html   used for listing taxonomies `[taxonomies]` defined in `config.toml` ("categories and "tags" by default)
    │   └── term.html       used for listing the single pages associated with each taxonomy's terms
    └── blog
        ├── list.html       used for listing the single pages associated with the "blog" section
        └── single.html     used for displaying a single page in the "blog" section





# 3D spinning ball on canvas

* [moul / amiga-ball](https://github.com/moul/amiga-ball)
* [3D ball demo](https://moul.github.io/amiga-ball/3d-canvas/)
* [Crystal Language spinning dodecahedron](https://crystal-lang.org/)





# Docker/Hugo workflow pain points

* Have to navigate to the right folder before starting the container

* These two are taken care of with [hugo-dde](https://github.com/blitterated/hugo-dde)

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

    I should set up `hugo -server` with DDE image so I can have a terminal with `hugo -server` running as a background task. How to handle reloads when adding a new file? Just `kill` and let S6 restart it?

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

### Hero banner issues with taxonomy pages

After adding the first article with tags and a category, rendering the term pages failed.

```text
ERROR 2022/08/29 19:01:16 render of "term" failed: "/blog/layouts/_default/baseof.html:4:5": execute of template failed: template: _default/term.html:4:5: executing "_default/term.html" at <partial "head-section.html" .>: error calling partial: "/blog/layouts/partials/head-section.html:6:37": execute of template failed: template: partials/head-section.html:6:37: executing "partials/head-section.html" at <resources.Get>: error calling Get: dirs not supported resource types: &{0xc00099cba0 0xc000486000}
ERROR 2022/08/29 19:01:16 render of "term" failed: "/blog/layouts/_default/baseof.html:4:5": execute of template failed: template: _default/term.html:4:5: executing "_default/term.html" at <partial "head-section.html" .>: error calling partial: "/blog/layouts/partials/head-section.html:6:37": execute of template failed: template: partials/head-section.html:6:37: executing "partials/head-section.html" at <resources.Get>: error calling Get: dirs not supported resource types: &{0xc00099cea0 0xc0008b8640}
ERROR 2022/08/29 19:01:16 render of "term" failed: "/blog/layouts/_default/baseof.html:4:5": execute of template failed: template: _default/term.html:4:5: executing "_default/term.html" at <partial "head-section.html" .>: error calling partial: "/blog/layouts/partials/head-section.html:6:37": execute of template failed: template: partials/head-section.html:6:37: executing "partials/head-section.html" at <resources.Get>: error calling Get: dirs not supported resource types: &{0xc00099d1a0 0xc000266c80}
ERROR 2022/08/29 19:01:16 render of "section" failed: "/blog/layouts/_default/list.html:5:20": execute of template failed: template: _default/list.html:5:20: executing "main" at <.URL>: can't evaluate field URL in type page.Page
Error: Error building site: failed to render pages: render of "term" failed: "/blog/layouts/_default/baseof.html:4:5": execute of template failed: template: _default/term.html:4:5: executing "_default/term.html" at <partial "head-section.html" .>: error calling partial: "/blog/layouts/partials/head-section.html:6:37": execute of template failed: template: partials/head-section.html:6:37: executing "partials/head-section.html" at <resources.Get>: error calling Get: dirs not supported resource types: &{0xc0006334d0 0xc0001e6640}
Built in 1384 ms
```

This is because there is no frontmatter with the necessary field for rendering a hero banner.

```yaml
image:
   hero: audio-vaporwave-fence.png
```

The `layouts/_default/baseof.html` passes the context for the current page being rendered into `layouts/partials/head-section.html`. This context normally includes the frontmatter that has the hero banner filename.

```text
{{ partial "head-section.html" . }}
```

`layouts/partials/head-section.html` then renders the style tag for the hero banner.

```text
{{ $heroBanner := resources.Get (.Params.image.hero) }}
<style>
.hero {
  background: url({{ $heroBanner.RelPermalink }}) center/cover
}
</style>
```

Without the frontmatter, `.Params.image.hero` is `nil`. When `resources.Get` is called with a `nil` parameter, you get `<resources.Get>: error calling Get: dirs not supported resource types`, which is the root error for all the errors above.

There isn't a way to add default frontmatter to taxonomy terms. Instead you have to create a custom term page for each term in each taxonomy. This is explained [here](https://gohugo.io/templates/taxonomy-templates/#displaying-custom-metadata-in-taxonomy-terms-templates) and [here](https://gohugo.io/content-management/taxonomies/#add-custom-metadata-to-a-taxonomy-or-term).

The workaround is to provide a [default](https://gohugo.io/functions/default/) hero banner filename.

```text
{{ $heroBannerFileName := .Params.image.hero | default "audio-vaporwave-towers.png" }}
{{ $heroBanner := resources.Get $heroBannerFileName }}
<style>
.hero {
  background: url({{ $heroBanner.RelPermalink }}) center/cover
}
</style>
```

### Markdown content pages not being rendered properly

The content on the first article was basically flat text. No styles where being applied based on Markdown headings or line breaks.
  
I'm using Bulma, and it turns out this is a known issue.

* [Not rendering Markdown](https://discourse.gohugo.io/t/not-rendering-markdown/21983)
* [Bulma doesn't work well with Markdown](https://github.com/jgthms/bulma/issues/1603)
* [Bulma | Content](https://bulma.io/documentation/elements/content/)

Basically, Hugo doesn't know or care about Bulma or the style classes it uses. However, Bulma provides a quick workaround with a single `div` style called `content`.

The workaround is to change the `block "main" .` code in `layouts\_default\baseof.html` from this:

```text
{{ block "main" .}}{{ end }}
```

to this:

```text
<div class="content">
  {{ block "main" .}}{{ end }}
</div>
```

