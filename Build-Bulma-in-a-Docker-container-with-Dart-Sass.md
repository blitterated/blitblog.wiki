### Create and jump into a directory for this experiment

```sh
mkdir sassbulma && cd $_
```

### Create a basic scss file to import default bulma styles

__NOTE:__ the `./bulma` directory won't exist until we pull down bulma with git.

```sh
cat <<-"EOF" > barebulma.scss
@charset "utf-8";
@import "./bulma/bulma.sass";
EOF
```

### Build a Docker image 

Rather than COPYing files in, we'll just bind mount the current directory. This way we can keep bulma and the other files around between runs for more experimentation.

```sh
docker build -t bulma_sass -f- . <<"EOB"
FROM archlinux:latest
WORKDIR /sass
RUN pacman -Syy
RUN yes | pacman -S dart-sass git
ENTRYPOINT ["/bin/bash"]
EOB
```

### Run a container

This will give us a shell prompt running in the container.

```sh
docker run -it --rm --init \
           -v "$(pwd)":/sass \
           -w /sass --name sassbulma \
           bulma_sass
```

### Pull down bulma, and build it with all defaults

```sh
git clone https://github.com/jgthms/bulma.git
sass barebulma.scss barebulma.css
less barebulma.css
```

### Clean up

Exit the container

```sh
exit
```

Don't run these until you're done playing around with this setup.

```sh
cd ..
rm -rf sassbulma/
docker rmi bulma_sass
```

## Same idea, but use yarn instead of git to pull down Bulma

### Create and jump into a directory for this experiment

```sh
mkdir sassbulmayarn && cd $_
```

### Create a basic scss file to import default bulma styles

__NOTE:__ the `./node_modules/bulma` directory won't exist until we pull down bulma with yarn.

```sh
cat <<-"EOF" > barebulma.scss
@charset "utf-8";
@import "./node_modules/bulma/bulma.sass";
EOF
```

### Build a Docker image 

Rather than COPYing files in, we'll just bind mount the current directory. This way we can keep bulma and the other files around between runs for more experimentation.

__NOTE:__ Not sure why, but the yarn install fails unless the package index is updated a _second_ time with `pacman -Syy`. Sorry for the programming by coincidence.

```sh
docker build -t bulma_sass_yarn -f- . <<"EOB"
FROM archlinux:latest
WORKDIR /sass
RUN pacman -Syy
RUN yes | pacman -S dart-sass
RUN pacman -Syy
RUN yes | pacman -S yarn
ENTRYPOINT ["/bin/bash"]
EOB
```

### Run a container

This will give us a shell prompt running in the container.

```sh
docker run -it --rm --init \
           -v "$(pwd)":/sass \
           -w /sass --name sassbulmayarn \
           bulma_sass_yarn
```

### Pull down bulma, and build it with all defaults

```sh
yarn add bulma
sass barebulma.scss barebulma.css
less barebulma.css
```

### Clean up

Exit the container

```sh
exit
```

Don't run these until you're done playing around with this setup.

```sh
cd ..
rm -rf sassbulmayarn/
docker rmi bulma_sass_yarn
```