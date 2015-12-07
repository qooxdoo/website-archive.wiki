## Creating Sub Pages

Pages in a distinct sub namespace are created as a separate repo.

Example: Pages below http://qooxdoo.github.com/demo are maintained in the gh-pages branch of a repo [demo](http://github.com/qooxdoo/demo).

To create such a new namespace of the website, follow the instructions of https://help.github.com/articles/creating-project-pages-manually/ , i.e.:

`git clone https://github.com/qooxdoo/demo.git`

`cd demo/`

`git checkout --orphan gh-pages`

`git rm -rf .`

`echo "demo" > index.html`

`git add index.html`

`git commit -a -m "Initial commit"`

`git push origin gh-pages`

