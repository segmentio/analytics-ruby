# analytics-ruby

Ruby client library for Segment (`analytics-ruby` gem). The code lives in `lib/segment/analytics/`
and is in maintenance mode: critical fixes only.

## Commands

Run from the repo root with Ruby 3.2+ and Bundler (see `devbox.json` and `.github/workflows/ci.yml`):

- Install: `bundle install`
- Test: `bundle exec rake spec` (specs are in `spec/`)
- Lint: `bundle exec rubocop`
- Build: `gem build ./analytics-ruby.gemspec`

CI runs RuboCop, the test suite on Ruby 3.2 and 3.3 (`bundle exec rake`), and a gem build.

## Releasing

See `RELEASING.md`. The version lives only in `lib/segment/analytics/version.rb`.
