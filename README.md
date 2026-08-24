# Reef tool template

Use this repository template to create a standalone interactive tool that Reef
can display in its right-hand panel. A tool is a static website: it must run
without a server and expose an HTML entry point.

## Get started

1. Create a repository from this template.
2. Rename `index.example.html` to `index.html`.
3. Rename `metadata.example.yml` to `metadata.yml` and complete every field.
4. Put the required files next to `index.html` or in subdirectories that use
   relative paths.

The validation workflow checks the manifest and entry point on every push and
pull request. A subject repository can then reference this tool by its GitHub
repository and a branch, tag, or commit SHA.

## Manifest contract

- `id`: stable URL identifier using lowercase letters, digits, and hyphens;
- `name`: display name;
- `version`: semantic version of the tool;
- `description`: short explanation of the tool;
- `author`: author or team;
- `entrypoint`: HTML entry point, usually `index.html`.

Example:

```yaml
id: my-tool
name: My tool
version: 1.0.0
description: A short description of the tool.
author: Your name
entrypoint: index.html
```

## Static-site requirements

- Do not require a backend or development server.
- Use relative URLs for scripts, stylesheets, images, and other assets.
- Keep every runtime file in the repository.
- Make the interface responsive because Reef may display it in a narrow side
  panel.

To use the tool in a subject, add it to the subject's `metadata.yml`:

```yaml
tools:
  - id: my-tool
    repository: your-account/my-tool
    ref: main
```
