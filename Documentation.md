## MkDocs

The documentation is generated using [MkDocs](https://www.mkdocs.org).

    mkdocs.yml            # The configuration file.
    docs/
        _static/          # Images used in the docs
        javascripts/      # JS configuration files for extensions.
        reference/        # HTML reference.
        index.md          # The documentation homepage.
        tutorial.md
        how-to-guides.md      
        reference.md      # Code references (auto-generated through `../scripts/gen_reference_page.py`).

In order to build OpenSquirrel documentation, run the following command in the root directory:

```shell
mkdocs build
```

You can serve the documentation locally to see, e.g., what the changes will look like in the browser:
```shell
mkdocs serve
```

The docs are hosted on GitHub pages. To deploy the docs run:
```shell
mkdocs gh-deploy
```

## Style guide

We use the [Google style guide](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings) for the docstring format.
