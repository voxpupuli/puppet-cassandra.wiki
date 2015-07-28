* Ensure all tests pass as expected.  There should already be a branch named
  after the release (e.g. v1.2.3) so merge all relevant branches onto it
  beforehand.  To find out which branches require to be merged in, run the
  following:

  ```git branch -a --no-merged```.

* Update the CHANGELOG.

* Edit the metadata with the new release number with one of the following:

  ```bash
  rake module:bump:major # Bump module version to the next MAJOR version
  rake module:bump:minor # Bump module version to the next MINOR version
  rake module:bump:patch # Bump module version to the next PATCH version
  ```

  The commit comment for the checking of ```metadata.json``` should simply be the version number (e.g. **v1.2.3**).

* Create a tag of the version number using:
  ```shell
  git tag 1.2.3
  git push --tags
  ```

* Run `spec build` and upload the package to the forge.