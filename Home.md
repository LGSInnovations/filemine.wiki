# Welcome to the FileMine wiki!

## How to update gh-pages

* `git checkout gh-pages`
* `git rebase master`
* `npm run`
* (in browser) `copy(document.documentElement.outerHTML)`
* in text editor, replace contents of index.html (but for now must re-add `<title>FileMine</title>` in `<head>`)
* `git add -A`
* `git commit -m "update gh-pages index.html"`
* `git push`
* `git checkout master`

(New code should be served within ~5 seconds at https://lgsinnovations.github.io/filemine/)