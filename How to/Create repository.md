# How to create a new repository

- [Definitions](#definitions)
- [Requirements](#requirements)
- [1: Creating the repository](#1-creating-the-repository)
  - [1-1: Using GitHub](#1-1-using-github)
- [2: Cloning](#2-cloning)
- [3: Modifying](#3-modifying)
  - [3-1: Automatically](#3-1-automatically)
  - [3-2: Manually](#3-2-manually)
- [4 (Optional): Further modifying](#4-optional-further-modifying)
- [5: Committing all the changes](#5-committing-all-the-changes)

## Definitions

- `<USER>`: Your GitHub username or name of an organization.
- `<REPO>`: Name of the new repository.
- `<PACKAGE>`: Name of the package.
- `<PROJECT>`: Human readable name of the project.
- `<DESCRIPTION>`: Description of the repository.
- `<NAME>`: Your name.
- `<EMAIL>`: Your public email address.
- `<YEAR>`: The current year written in long form (four digits).
- `<TIMEZONE>`: Your [IANA Time Zone](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

## Requirements

This template requires [Node.JS][node] version 16 minimum. Ensure that you have
installed the correct version of Node.JS by running `node --version`.

This template recommends [pnpm][pnpm] version 6. Ensure that you have installed
the correct version of pnpm by running `pnpm --version`.

[node]: https://nodejs.org/en/download/current
[pnpm]: https://pnpm.io

## 1: Creating the repository

### 1-1: Using GitHub

1. Open the [repository](https://github.com/esdmr/template).
2. Press on “Use this template”.
3. Select the owner (henceforth referred to as the `<USER>`) and the repository
  name (henceforth referred to as the `<REPO>`).
4. Optionally enter a description (henceforth referred to as the `<DESCRIPTION>`).
5. Select a visibility.
6. Do **not** check “Include all branches”.
7. Press on “Create repository from template”.

## 2: Cloning

1. Clone via git: `git clone https://github.com/<USER>/<REPO>`.
2. Change directory: `cd <REPO>`.
3. Install all the dependencies: `pnpm install`.

## 3: Modifying

### 3-1: Automatically

Run `node placeholder.cjs` and fill the placeholders for the script to
automatically patch them in all files.

### 3-2: Manually

- Modify `.github/pages-template/_includes/head_custom.html` to refer to the
  correct repository.
  ```diff
  -	src="https://esdmr.github.io/template/…
  +	src="https://<USER>.github.io/<REPO>/…
  ```
- Modify `.github/pages-template/_config.yml` to refer to the correct
  repository.
  ```diff
  -url: https://esdmr.github.io
  -baseurl: template/
  +url: https://<USER>.github.io
  +baseurl: <REPO>/
   aux_links:
     "Open repo in GitHub":
  -   - https://github.com/esdmr/template/
  +   - https://github.com/<USER>/<REPO>/
  ```
- Modify `CODE_OF_CONDUCT.md` to refer to the correct email address.
  ```diff
  -… esdmr0@gmail.com …
  +… <EMAIL> …
  ```
- Modify `LICENSE` to refer to the correct person.
  ```diff
  -Copyright (c) … Saeed M Rad
  +Copyright (c) <YEAR> <NAME>
  ```
- Modify `package.json`.
  ```diff
  -"name": "@esdmr/template",
  +"name": "<PROJECT>",
   "version": "0.0.0",
  -"private": true,
  -"description": "Template project",
  -"homepage": "https://github.com/esdmr/template#readme",
  -"bugs": "https://github.com/esdmr/template/issues",
  -"repository": "https://github.com/esdmr/template",
  +"description": "<DESCRIPTION>",
  +"homepage": "https://github.com/<USER>/<REPO>#readme",
  +"bugs": "https://github.com/<USER>/<REPO>/issues",
  +"repository": "https://github.com/<USER>/<REPO>",
   "license": "MIT",
  -"author": "Saeed M Rad <esdmr0@gmail.com> (https://github.com/esdmr)",
  +"author": "<NAME> <<EMAIL>> (https://github.com/<USER>)",
  ```
- Modify `README`. (Note: The following diff may be outdated.)
  ```diff
  -# Template Project
  -[![GitHub workflow](https://img.shields.io/github/workflow/status/esdmr/template/CI/master?label=test&labelColor=0F0F0F&logo=github)][workflow]
  -[![Codecov coverage](https://img.shields.io/codecov/c/gh/esdmr/template/master?labelColor=0F0F0F&logo=CodeCov&logoColor=FF66B0)][codecov]
  -[![License](https://img.shields.io/github/license/esdmr/template?labelColor=0F0F0F&color=005C9A)][license]
  +# <PROJECT>
  +[![GitHub workflow](https://img.shields.io/github/workflow/status/<USER>/<REPO>/CI/master?label=test&labelColor=0F0F0F&logo=github)][workflow]
  +[![Codecov coverage](https://img.shields.io/codecov/c/gh/<USER>/<REPO>/master?labelColor=0F0F0F&logo=CodeCov&logoColor=FF66B0)][codecov]
  +[![License](https://img.shields.io/github/license/<USER>/<REPO>?labelColor=0F0F0F&color=005C9A)][license]
   [![NodeJS version](https://img.shields.io/badge/node-≥16-005C9A?labelColor=0F0F0F&logo=node.js&logoColor=00B834)][node]
   [![pnpm version](https://img.shields.io/badge/pnpm-6-005C9A?labelColor=0F0F0F&logo=pnpm)][pnpm]

  -[workflow]: https://github.com/esdmr/template/actions/workflows/ci.yml
  -[codecov]: https://codecov.io/gh/esdmr/template
  -[license]: https://github.com/esdmr/template/blob/master/LICENSE
  +[workflow]: https://github.com/<USER>/<REPO>/actions/workflows/ci.yml
  +[codecov]: https://codecov.io/gh/<USER>/<REPO>
  +[license]: https://github.com/<USER>/<REPO>/blob/master/LICENSE
   [node]: https://nodejs.org/en/download/current
   [pnpm]: https://pnpm.io

  -This is a template for TypeScript projects.
  -Further information at [the wiki](https://github.com/esdmr/template/wiki).
  +<DESCRIPTION>
  ```
  ```diff
  -npm install --save @esdmr/template
  +npm install --save <PACKAGE>
   # Or
  -yarn add @esdmr/template
  +yarn add <PACKAGE>
   # Or
  -pnpm install @esdmr/template
  +pnpm install <PACKAGE>
  ```
  ```diff
  -git clone https://github.com/esdmr/template.git
  +git clone https://github.com/<USER>/<REPO>.git
  ```
  ```diff
  -Available at [the GitHub Pages](https://esdmr.github.io/template/).
  +Available at [the GitHub Pages](https://<USER>.github.io/<REPO>/).
  ```
- Modify `renovate.json` to refer to the correct timezone.
  ```diff
  -  "timezone": "IR",
  +  "timezone": "<TIMEZONE>",
  ```

## 4 (Optional): Further modifying

All the following steps are optional.

- Modify `.github/ISSUE_TEMPLATE`.
- Create `.github/pages-template/_includes/footer_custom.html`.
- Change the license.
  - Modify `LICENSE`.
  - Modify `package.json` at `license`.
- Remove the Codecov badge of `README.md` to remove coverage status.
- Amend the description of `README.md`.
- Modify or remove the “Template” section of the `README.md`.
- Modify `renovate.json`.
- Remove `renovate.json` to remove automatic upgrades.

## 5: Committing all the changes

- Run `git commit -am "Fill template placeholders"`.
- Run `git push origin`.
