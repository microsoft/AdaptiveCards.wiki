Specs are NOT authored in the GitHub issues themselves. They are authored in the git repository, in a `specs` folder.

For a given feature, when spec'ing it out...

1. Branch the git repository
1. Update the JSON schema file with the new properties/elements/enums
  1. Edit the files in `schemas/src`
  1. Then see `source/nodejs/typed-schema` for how to generate the Adaptive schema... our schema is compiled from these source files. This will also generate new `specs` files or update the existing specs files
1. Add rendering details to the `specs` files
1. Create a pull request, make sure to mention the feature issue number.

Then we'll review the pull request!