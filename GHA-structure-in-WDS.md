## GHA structure in WDS (as of 4.11.24)
```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
graph LR;
    pr([on PR])
    push([on push])
    dispatch([on dispatch])
    pacts[publish-pacts.yml]
    buildtest[build-and-test.yml]
    buildint[build-and-integration-test.yml]
    docker[publish-docker.yml]
    python[release-python-client.yml]
    tag3[tag-0.3.0.yml]
    appvers[publish-app-version.yml]
    release[release-drafter.yml]
    subdep[submit-dependencies.yml]
    tag[tag.yml]
    java[publish-java-client.yml]
    e2e[run-e2e-tests.yml]
    bee["create-bee(action)"]
    landing["landing-zone-attach(action)"]
    pr-->|to main|pacts
    pr-->|all branches|buildint
    pr-->|all branches|buildtest
    pr-->|all branches|docker
    pr-->|all branches|python
    push-->|all branches|buildtest
    push-->|to main|docker
    push-->|to main|pacts
    push-->|to main|release
    push-->|to main|subdep
    dispatch-->|schedule or manual|e2e
    dispatch-->|manual|tag
    pacts-->|calls|tag3
    e2e-->|uses|bee
    e2e-->|uses|landing
    tag-->|calls|python
    tag-->|calls|java
    tag-->|calls|docker
    tag-->|calls|appvers

```
### What each workflow does
| Workflow    | Jobs |
| -------- | ------- |
| build-and-integration-test.yml  | `./gradlew integrationTest`, upload test reports (only on failure)   |
| build-and-test.yml | `./gradlew --build-cache --scan test jacocoTestReport`, sonar scan, upload test reports (only on failure)    |
| publish-app-version.yml    | create terra-helmfile PR, set version in dev   |
| publish-docker.yml |  build docker image, tag with new version and/or git hash, push image to GCR and ACR, report version to Sherlock |
| publish-java-client.yml | build, push java client to artifactory |
| publish-pacts.yml | bumps tag, builds consumer contract tests, publish pacts to pact broker, run can-i-deploy |
| release-drafter.yml | updates draft for next release |
| release-python-client.yml | builds python client, runs pytest, publish to pypi (only on main) |
| run-e2e-tests.yaml | create-bee, attach-landing-zone, run e2e test, destroy-bee, report workflow result |
| submit-dependencies.yml | generates and submits dependency graph for dependabot |
| tag-0.3.0.yml | bumps tag to new version |
| tag.yml | bumps tag to new version, call python client, call java client, call docker image, creates a release, call publish app version|


## Proposed new GHA structure
```mermaid
%%{init: {"flowchart": {"defaultRenderer": "elk"}} }%%
graph LR;
    pr([on PR])
    push([on push])
    dispatch([on dispatch])
    pacts[publish-pacts.yml]
    buildtest[build-and-test.yml]
    buildint[build-and-integration-test.yml]
    docker[publish-docker.yml]
    python[release-python-client.yml]
    tag3[tag.yml]
    appvers[publish-app-version.yml]
    release[release-drafter.yml]
    subdep[submit-dependencies.yml]
    tag[tag-and-publish.yml]
    java[publish-java-client.yml]
    e2e[run-e2e-tests.yml]
    bee["create-bee(action)"]
    landing["landing-zone-attach(action)"]
    pr-->|to main|pacts
    pr-->|all branches|buildint
    pr-->|all branches|buildtest
    pr-->|all branches|docker
    pr-->|all branches|python
    push-->|all branches|buildtest
    push-->|to main|docker
    push-->|to main|pacts
    push-->|to main|release
    push-->|to main|subdep
    dispatch-->|schedule or manual|e2e
    dispatch-->|manual|tag
    pacts-->|calls|tag3
    e2e-->|uses|bee
    e2e-->|uses|landing
    tag-->|calls|python
    tag-->|calls|java
    tag-->|calls|docker
    tag-->|calls|appvers
    tag-->|calls|tag3
    bumpskip["bump-skip(action)"]
    buildtest-->|uses|bumpskip
    buildtest-->|"calls (on push to main)"|docker
```
Changes: 
- `tag.yml` renamed to `tag-and-publish.yml` 
- `tag-0.3.0.yml` renamed to `tag.yml`
- Instead of directly bumping the tag, `tag-and-publish.yml` now calls `tag.yml`
- `tag-and-publish.yml` does a *minor* bump - this is used for WDS releases.  Merges to main continue to do *patch* bumps.
- `build-and-test.yml` also calls `publish-docker.yml` on push to main, so that a docker image is available and known to Sherlock for every version.