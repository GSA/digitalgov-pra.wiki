To add a subpage to an existing section, create a new file within the section's folder.

For example, if a new page needs to be added to the "Additional resources" section, start by navigating to `/_pages/additional-resources/` in GitHub and once in the proper folder, follow these steps:

* Click the `Create new file` button in the top right corner [[images/create-page.png]]
* Name the new file, ensuring that there are no space or special characters in the filename and that it ends with the `/.md` file extension. The filename chosen here will also be what is reflecting the the url (pra.digital.gov/additional-resources/new-page/) [[images/name-file.png]]
* Add the following front matter to the top of the page:
  ```
  ---
  title: My new page
  ---
  ```
  This title will be used for the main page heading, as well as the link in the section's side navigation.
* Continue adding content to the page beneath the front matter. Once completed, commit the file on a new branch in order to start the pull request process.