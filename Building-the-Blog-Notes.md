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

__Steps under consideration:__

1. Create a hugo site
2. Create a hugo theme
3. Bring in Bulma
4. Hugo pipe for building bulma?

__Question:__ What about webpack?  
__Answer:__ Looked into it. I can probably get what I need from Hugo for CSS and JS for now. May look into Vite later since the point of Hugo is performance builds.

# Workflow

- Start container
- Start server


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

- add some posts to `content/posts/`




### Tutorials

- [Cloud Cannon - Getting Started with Hugo](https://cloudcannon.com/community/learn/hugo-tutorial/getting-started/)
- [freeCodeCamp - How to Create Your First Hugo Blog: a Practical Guide](https://www.freecodecamp.org/news/your-first-hugo-blog-a-practical-guide/)


