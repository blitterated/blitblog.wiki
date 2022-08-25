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
- Start server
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

- 

TODO:

- create an archetype for blog post front matter: `archetypes/blog.md`

- add some blog posts to `content/blog/`
  - something separate for `blits`? Should it be `posts` or `articles` instead?

- Chose git sub-modules over npm/yarn for now. I want to deal with as little of the javascript ecosystem as possible.

- Pull in Bulma and build with hugo pipes




# Adding Bulma to Hugo as a git sub-module

[Good introduction](https://pakstech.com/blog/hugo-sass/)

1. Create a sub-module in the `assets/` directory.

   ```sh
   git submodule add https://github.com/jgthms/bulma.git
   ```

1. Add the following into `layouts/partials/head-section.html`

   ```html
   {{ $bulma := resources.Get "bulma/bulma.sass" | resources.ToCSS (dict "outputStyle" "compressed") | fingerprint }}
   <link rel="stylesheet" href="{{ $bulma.Permalink }}">
   ```


# Git Sub-modules

### Cloning the main repo and sub-modules separately

1. Pull down the main repo

   ```sh
   git clone git@ghbb:blitterated/blitblog.git
   ```

1. Initialize and pull the sub-modules

   * Separately

      1. Initialize the sub-modules

      ```sh
      git submodule init
      ```

      1. Pull the sub-modules

      ```sh
      git submodule update
      ```

   * In one shot

      ```sh
      git submodule update --init
      ```

      Or if there's nested sub-modules

      ```sh
      git submodule update --init --recursive
      ```


### Cloning the main repo and sub-modules in one shot

```sh
git clone --recurse-submodules git@ghbb:blitterated/blitblog.git
```


### Issue with tree command

`tree` allows you to ignore files and directories with the `-I` switch. But this is broken for sub directories. Since Bulma is in a sub-module that's in a subdirectory of `assets/`, I have to use the following work around.

```sh
tree -I "assets|resources"; tree -I bulma assets
```

Same issue, no answers:

* [Exclude subdirectory pattern for the tree command not working](https://unix.stackexchange.com/questions/537321/exclude-subdirectory-pattern-for-the-tree-command-not-working?rq=1)
* [Exclude sub-directories from tree output](https://unix.stackexchange.com/questions/412059/exclude-sub-directories-from-tree-output?noredirect=1&lq=1)
* [How can a subdirectory such as docs/subdoc/ be excluded?](https://unix.stackexchange.com/questions/47805/how-do-we-specify-multiple-ignore-patterns-for-tree-command#comment740475_47806)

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

