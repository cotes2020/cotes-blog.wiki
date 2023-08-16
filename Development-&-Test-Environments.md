## Run Jekyll Server

### Compiling JS files

To run the project, you need to compile JS for it. So setup [Node.js](https://nodejs.org/) first, then run the following
command.

```console
npm i && npm run build
```

The compiled output (`*.min.js`) will be in `assets/js/dist/`.

### Setup Jekyll

Follow the instructions in the [Jekyll Docs][jekyll-docs] to complete the installation of the basic environment.
[Git](https://git-scm.com/) also needs to be installed.  

Before the first run, go to the root directory and install the dependencies:

```console
bundle
```

And then start the local server.

```console
./tools/run
```

## Modifying JavaScript

If your changes involve JavaScript, please read the following sections.

### Inline JavaScript / JSON comments

For inline JS (code between `<script>` and `</script>`) or JS / JSON file containing [Front Matter][front-matter],
if you want to add comments to it, please use `/* */` instead of two slashes `//`. Because in a production environment,
[jekyll-compress-html][html-compressor] will compress the HTML file, but it does not handle `//` correctly and therefore
breaks the HTML structure.

### External JavaScript

If you changed the files in the `_javascript/` directory, 
then you need to rebuild the JS. During the development, real-time debugging can be performed through the following
commands:

Firstly, start a Jekyll server:

```console
./tools/run
```

And then open a new terminal sessioin and run:

```console
npm run watch
```

When you are finished developing, press <kbd>ctrl</kbd> + <kbd>C</kbd> to end the `npm` process above, and then run the
`npm run build` command. The new compressed JS files will be exported to `assets/js/dist/`.

## How To Pass the CI Tests

This project has [CI][ci] turned on. In order for your pull request to pass the test,
please read the following.

### Verify the Commits

Before you create a git commit, please complete the following setup.

Install `commitlint` & `husky`:

```console
npm i -g @commitlint/{cli,config-conventional} husky
```

And then enable `husky`:

```console
husky install
```

### Check the Core Functionality
  
```console
bash ./tools/test
```

### Check the SASS Code Style

```console
npm test
```

[jekyll-docs]: https://jekyllrb.com/docs/installation/
[front-matter]: https://jekyllrb.com/docs/front-matter/
[html-compressor]: https://github.com/penibelst/jekyll-compress-html
[ci]: https://en.wikipedia.org/wiki/Continuous_integration
