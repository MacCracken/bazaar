# Releasing in step with zugot

A bazaar release has the same version as the zugot tag it was validated against. `release.yml` refuses to
publish unless the git tag, `VERSION` and `[deps.zugot].tag` are equal. `cyrius deps` downloads that tag, so
nothing below can start until zugot's release is public.

The commands use 1.0.9 as the example; put the new zugot version in its place. bazaar may skip a zugot release, as it
skipped 1.0.3, 1.0.4 and 1.0.8.

## 1. Check that zugot's tag is public

```sh
curl -s -o /dev/null -w '%{http_code}\n' https://github.com/MacCracken/zugot/releases/tag/1.0.9
```

It must print `200`.

## 2. Move the version

- `VERSION`: `1.0.9`
- `cyrius.cyml`, under `[deps.zugot]`: `tag = "1.0.9"`
- `README.md`: the *Current release* line
- `CHANGELOG.md`: under `## [Unreleased]`, add `## [1.0.9] - <date>` with the new commit pin from step 3

## 3. Resolve zugot again

The old lock holds the old tag's commit, and the resolver keeps it. Delete it, and the vendored copies:

```sh
rm -rf cyrius.lock lib
cyrius deps
cyrius deps --verify
cyrius deps --locked
```

Check that the new index is the published one. Each pair must be equal:

```sh
head -1 cyrius.lock
curl -s https://api.github.com/repos/MacCracken/zugot/commits/1.0.9 | grep -m1 '"sha"'

sha256sum lib/zugot.cyr
curl -s https://raw.githubusercontent.com/MacCracken/zugot/1.0.9/dist/zugot.cyr | sha256sum
```

## 4. Run what CI runs

```sh
cyrius lint scripts/validate_recipes.cyr
cyrius vet scripts/validate_recipes.cyr
cyrius build scripts/validate_recipes.cyr build/bazaar-validate
./build/bazaar-validate
sh tests/run.sh
sh benches/run.sh --check
```

1.0.9 gave 90 recipes checked against 543 zugot names, with no errors, and 13 tests passed.

## 5. Commit, tag `1.0.9`, push

`cyrius.lock` is part of the commit. `lib/` and `build/` are not.

## 6. Afterwards, in zugot

`base/bazaar.cyml` names bazaar's release file and its hash, so it can only move once this release is out. Put the
new version, URL and `sha256` in it for zugot's next release.
