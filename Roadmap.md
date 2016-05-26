# Continuous Delivery

I want this site continuously deployed to production triggered from a merge to master on github (likely a pull request). It seems I should mostly work backwards to automate this process.

I expect the eventual flow will work like this:

1. Merge to master triggers build step
1. Build runs tests
1. If tests pass, create container(s)
1. Deploy container(s) to registry
1. Trigger host to pull down latest container(s)
1. Restart container(s), if necessary

## Phase 1
Define how containers are deployed to server. Right now, running the `make deploy` action manually deploys the containers. However, it requires context and keys set locally. Thinking of deploying to the registry first, and figuring out how server pulls container(s) down, as well as figuring out how/when to restart.

## Phase 2
Get CircleCI building the containers and deploying to registry.

## Phase 3
Get CircleCI triggered off of master merges.

## Phase 4
Add tests for CircleCI to run.