[Buildkite](https://buildkite.com/about) is a web service designed to give software development teams an easier way to self-host their continuous integration tooling.

Open Food Network use it for:

* running tests on feature branches
* deploying via git webhooks to staging and production servers

## UK process

* If a branch is pushed that has a name starting with `uk/` it will be automatically tested by the **UK branches** project.
* Branches can be deployed using the **UK deployment** project. Manually start a build based on a given branch (default is master) using this to push that branch to UK Staging. If this is sucessful and Staging looks good, the next step can be unlocked to trigger a push to production.

