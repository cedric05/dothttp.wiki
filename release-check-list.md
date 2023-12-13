

# dothttp
> https://github.com/cedric05/dothttp
- [ ] update version in https://github.com/cedric05/dothttp/blob/main/dothttp/__version__.py
- [ ] push to main branch
- [ ] create release/tag with `v0.0.49a1`(where 49 version, alpha 1) from main branch via https://github.com/cedric05/dothttp/releases/new
- [x] github actions will publish publish to pypi (mostly taken care of github actions)

https://blog.marcnuri.com/triggering-github-actions-across-different-repositories/

# dothttp-wasm
> https://github.com/cedric05/dothttp-wasm/
- [ ] apply patch from https://github.com/cedric05/dothttp-wasm
- [ ] publish to pypi (automation started) via invoking action https://github.com/cedric05/dothttp-wasm/actions/workflows/python-publish.yml with `version of dothttp-wasm to release` as `v0.0.49a1`(where 49 version, alpha 1)

# dotextensions-build
> https://github.com/cedric05/dotextensions-build
- invoke github actions via https://github.com/cedric05/dotextensions-build/actions/workflows/release.yml with params:
 - set `dothttp python package version` to `0.0.49a1` (exclude `v` from version of dothttp)
 - set `binary version of python package` to `0.0.49a1` (exclude `v` from version of dothttp)  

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


# dotbook
> https://github.com/cedric05/dotbook
- [ ] release dotbook