Lets say we want to release new version of dothttp (M.m.pa1). you will also want to update all dependent versions (dothttp-wasm, dotextensions-build, dothttp-runner, dothttp-playground)

Following docs explain versioning process above repos and actions to take. 
versions of dothttp will look like `M.m.pa1` where `M` denotes major version, `m` denotes minor version, `p` denotes patch version, `a` denotes alpha (kind of prerelease) and `1` denotes number of prereleases.



# dothttp
> https://github.com/cedric05/dothttp
- [ ] update version in https://github.com/cedric05/dothttp/blob/main/dothttp/__version__.py
- [ ] push to main branch
- [ ] create release/tag with `vM.m.pa1` from main branch via https://github.com/cedric05/dothttp/releases/new
- [x] github actions will publish publish to pypi (mostly taken care of github actions)

https://blog.marcnuri.com/triggering-github-actions-across-different-repositories/

# dothttp-wasm
> https://github.com/cedric05/dothttp-wasm/
- [ ] apply patch from https://github.com/cedric05/dothttp-wasm
- [ ] publish to pypi (automation started) via invoking action https://github.com/cedric05/dothttp-wasm/actions/workflows/python-publish.yml with `version of dothttp-wasm to release` as `vM.m.pa1` (add prefix `v` to tag name)

# dotextensions-build
> https://github.com/cedric05/dotextensions-build
- invoke github actions via https://github.com/cedric05/dotextensions-build/actions/workflows/release.yml with params:
 - set `dothttp python package version` to `M.m.pa1` (exclude prefix `v` from dothttp tag you created)
 - set `binary version of python package` to `M.m.pa1` (exclude `v` from dothttp tag you created)
 - No need to update python version.   

# dothttp-runner
> https://github.com/cedric05/dothttp-runner
- [ ] add changelog to changelog.md file in repo, version in package.json, and [contants.ts](https://github.com/cedric05/dothttp-runner/blob/dev/src/models/constants.ts#L60)
- [ ] push to main branch
- [ ] create tag from main branch
- [ ] publish to https://marketplace.visualstudio.com/
- [ ] verify installing latest version

# dothttp-runner dependency update dothttp
> https://github.com/cedric05/dothttp-runner/blob/VERSION/version.json
- [ ] get urls from #dotextensions-build add new entry
- [ ] update

# dothttp-docs
> https://github.com/cedric05/dothttp-docs
- [ ] update docs and release announcement

# dothttp-playground
> https://github.com/cedric05/dothttp-playground
- [ ] add new templates
- [ ] update version of dothttp-wasm (https://github.com/cedric05/dothttp-playground/blob/main/src/worker/worker.ts#L86)


# dotbook
> https://github.com/cedric05/dotbook
- [ ] release dotbook