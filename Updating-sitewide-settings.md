There are sitewide several configuration options that can be changed in the [_config.yml](https://github.com/GSA/pra.gov/blob/demo/_config.yml) file.

```
title: PRA.gov
```
The `title` value is displayed in all page titles (the title displayed in the browser window's tab, or when bookmarking a page). It is shown after the page name on all pages, in the following format: `Page title | PRA.gov`
```
description: A resource to help federal employees comply with the Paperwork Reduction Act (PRA)
```
The `description` value is the default meta description of the page, and is shown by default for all pages, unless a `description` value is provided for the specific page.
```
email: pra@omb.eop.gov
```
The `email` value contains the email address that is referenced sitewide for generic site feedback.
```
github:
  organization: GSA
  repository: pra.gov
  default_branch: demo
```
The `github` value descriptions the location of the GitHub repository, and is used to generate the `Help us improve this site on GitHub.` links found in the footer of all pages.