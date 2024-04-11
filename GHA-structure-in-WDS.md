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
    buildtest-->|calls|tag3
    bumpskip["bump-skip(action)"]
    buildtest-->|calls|bumpskip
```
Changes: 
- `tag.yml` renamed to `tag-and-publish.yml` 
- `tag-0.3.0.yml` renamed to `tag.yml`
- Instead of directly bumping the tag, `tag-and-publish.yml` now calls `tag.yml`
- `build-and-test.yml` now also calls `tag.yml` with a bump-check to only bump for push to main