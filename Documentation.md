SoCo has [Sphinx](http://sphinx-doc.org/)-based documentation, located in the `doc` subdirectory.

In addition to the Python packages in the `requirements-dev.txt` file, the [Graphviz](https://graphviz.org/download) package must be installed on your platform to generate some of the images.

To generate the output files, cd into the `doc` directory and run `make html`. Running `make` without a target gives you a list of available formats (such as epub, latex, pdf, man pages, etc).

If you want to help with extending the documentation, have a look at [Quick reStructuredText](http://docutils.sourceforge.net/docs/user/rst/quickref.html) and [Sphinx documentation contents](http://sphinx-doc.org/contents.html).

The documentation is also automatically [published on-line](https://soco.readthedocs.org/en/latest/) at [Read the Docs](https://readthedocs.org/).