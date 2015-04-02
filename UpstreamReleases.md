Herokuish is meant to stay up to date with latest cedarish and buildpacks. So far the process of bumping versions is manual, and then tests might fail because of other changes, requiring us to fix test apps, make sure the buildpack release is stable, make sure cedarish is up to date, etc. 

Ideally, this is what I'd like to see:

Each buildpack gets its own herokuish branch. CI is set up to only test the buildpack's test app. That part is easy. The next part is more difficult.

When new buildpacks are released (as tagged released on github), we trigger a change in the buildpack branch's source to use that new release. This triggers the CI to test that version of the buildpack. 

This will let us always see if the latest buildpack release is passing with herokuish. 

If the test passes, it can open a PR against master with the bumped version. A maintainer can simply merge, knowing the buildpack release won't break herokuish.

This will keep herokuish more up to date with buildpack releases, catch problems as they happen, and make maintainers lives easier.

A similar process can be set up for cedarish. A cedarish branch is set up that is bumped and triggered on new releases of cedarish. Passing tests of this branch open a PR against master. 