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
