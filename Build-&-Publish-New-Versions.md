There are a few key steps to publishing new versions of this module:
- Update the package.json and increase the version number.
- Run the build command `npm run build` to update the minified bundles in the dist folder.
- Create a pull request with these new changes.

Automation via github actions will automatically publish the new version once the pull request is merged, if a version change is detected in the package json.