# Changelog

The Convert Ruby SDK publishes its release history through **GitHub Releases**. By design, the gem ships **no `CHANGELOG.md`** in the repository — the changelog lives entirely on GitHub Releases (the gemspec's `changelog_uri` points there).

## Where to find releases

**→ [github.com/convertcom/ruby-sdk/releases](https://github.com/convertcom/ruby-sdk/releases)**

Each release lists the version, the publish date, and notes grouped by change type (Features, Bug Fixes, Refactoring).

## How releases are produced

Releases are **fully automated** and run only from `main` — there is no manual version bump and no `rake release` task. The pipeline (semantic-release) reads the merged [Conventional Commit](https://www.conventionalcommits.org/) subjects since the last release, computes the next semantic version, publishes the gem to RubyGems via OIDC Trusted Publishing, then tags `vX.Y.Z` and creates the GitHub Release with generated notes.

Which commit types drive a release:

| Commit type | Release | In notes |
|---|---|---|
| `fix:` | patch | Yes (Bug Fixes) |
| `feat:` | minor | Yes (Features) |
| `refactor:` | per preset | Yes (Refactoring) |
| `BREAKING CHANGE:` footer / `!` marker | **major** | Yes |
| `chore:`, `docs:`, `ci:`, `test:`, `style:`, `perf:` | none | No (hidden) |

All tags use the `v` prefix (`v1.0.0`, `v1.2.3`).

## Installing a specific version

Pin a version in your `Gemfile` for reproducible builds:

```ruby
gem "convert_sdk", "~> 1.0"
```

Published versions are listed on the [RubyGems listing](https://rubygems.org/gems/convert_sdk) and the [GitHub Releases page](https://github.com/convertcom/ruby-sdk/releases).

## Related pages

- [Installation](https://github.com/convertcom/ruby-sdk/wiki/Installation) — add and pin the gem
- [Testing](https://github.com/convertcom/ruby-sdk/wiki/Testing) — the release-blocking verification gates
