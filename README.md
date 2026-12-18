# dorian-website

## Project setup
```
yarn install
```

### Compiles and hot-reloads for development
```
yarn serve
```

### Compiles and minifies for production
```
yarn build
```

### Lints and fixes files
```
yarn lint
```

### Deploy to GitHub Pages
```
yarn deploy
```

For local development or manual deployments, copy `.env.example` to `.env.local` and fill in the
EmailJS values. The GitHub Actions deployment requires repository secrets named
`VUE_APP_EMAIL_SERVICE`, `VUE_APP_EMAIL_TEMPLATE`, and `VUE_APP_EMAIL_PUBLICKEY`; it builds the
site on pushes to `master` and publishes the generated `dist` directory to `gh-pages`.
Manual runs require confirming `confirm_live_deploy`; they publish the selected branch to the live
site.

These `VUE_APP_` values are included in the public client-side bundle. Only use EmailJS public
configuration values here, never private credentials.

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).
