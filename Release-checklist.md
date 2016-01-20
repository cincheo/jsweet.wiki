Current release: CURRENT-SNAPSHOT

- check travis for build success
- change release number in pom.xml to X.Y.Z
- tag github repo
- check travis for new build success
- check in the maven repo that the artifact is there
- change current version on the website
- increment API translator version
- release stable APIs
- test release on examples
- announce release

Once release is validated (if not, the build number should be incremented and release should be done again), start moving to next release.

Next release: NEXT

- update supported transpiler version in API translator
- change release number in pom.xml to NEXT-SNAPSHOT
- check travis for build success
- check in the maven repo that the artifact is there
- deploy API snapshots

Work like before until next release.