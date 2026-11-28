source "https://rubygems.org"

# Specify your gem's dependencies in sord.gemspec
gemspec

# Parlour's integration branch, with the unreleased Parlour PRs sord needs
gem 'parlour', github: 'apiology/parlour', branch: '2026-10-21'

# Not in gemspec so it doesn't get distributed or depended on by the built gem.
# Used by resolver tests, to ensure Sord can import bundled RBIs from gems.
gem 'resolver-test', path: 'spec/resolver-test-gem'
