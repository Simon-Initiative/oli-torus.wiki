## Feature development / bug fixing

1. Developer performs feature work or bug fix on a branch off of `master`. 
2. Developer opens a pull request against `master` once the work is completed. The PR should include a change to `CHANGELOG.md` summarizing the work. 
3. Reviewer reviews the PR and either requests changes or approves.
4. After approval, the reviewer **squashes and merges** to master, updating the commit message to provide a message that summarizes the entirety of the work item. This aggregate commit message must be prefixed with either `[BUG FIX]` or `[FEATURE]`.  

TODO: include a screenshot of the exact spot where one updates this aggregate commit message. 

## Release

1. Developer opens a PR against `master` to update the version in `mix.exs` and to update the release date within `CHANGELOG.md`. 
2. PR lands to `master` with a commit message of `[RELEASE] x.y.z` with the appropriate version number.  
3. A PR is opened to merge `master` to `test`, after it builds and merged any required testing is done on `tokamak.oli.cmu.edu`
4. A PR is opened to merge `master` to `prod`.  After it builds it is merged to trigger the deployment to production. 

## Examples

The following is an example of what the above guidelines yield in the commit history on `master`:

```
[RELEASE] v0.4.1
[BUG FIX] Restored ability to sort media items by size
[BUG FIX] Corrected position of image thumbnails within media library
[FEATURE] Added new Ordering activity type
```