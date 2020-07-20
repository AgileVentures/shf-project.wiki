# SHF RSpec guidelines

## Style Guide [WIP]

A .rubocop.yml file is provided with the project, configured to also check RSpec and Rails styles.

This can be used with an editor or IDE to check or autocorrect code in the tests; alternatively it is possible to run `bundle exec rubocop` from the command line, with the option to auto-fix file (`bundle exec rubocop -a`).

**Note:** this is not yet enforced, as we are still setting up the configuration file and gems for rubocop.

## Run examples in random order

RSpec is configured to run with `--order random` by default.

This helps to find out if there is a global state changed by another example, or even if there are some code smells around.

More in general, examples should be isolated from one another, and only dependent on example groups, for example for global state.
The random order option will still keep examples inside a group together, randomizing their order only inside the group.

For those situations where it makes sense to run the tests in order, run them with `bin/rspec --order d`; for example, to have a more documentation-oriented view of the examples, you could run: `bin/rspec --format d --order d`.

## Be mindful of the Database Cleaner gem's scope of operation

SHF tests use [DatabaseCleaner](https://github.com/DatabaseCleaner/database_cleaner) to keep the test database clean between examples.

It does so by opening a DB transaction before each example and resetting it at the end. This means that models created before the hook before(:example) is fired or after the hook append_after(:example) is fired will persist in the database between tests, polluting the environment for the following tests.

Possibly any operation that could interfere with a DB transaction could cause an inconsistent database state.

## Try not to test a behaviour more than once

Faster tests make developers happy, slow tests tend to encourage a sloppier coverage. While it is usually possible to test using only a subset of examples during development, the full suite should be run at least once locally.

One way to alleviate this is to avoid testing something we already covered while inside a new test. A typical examples would be dabatase operations in unit testing. We know the database works, we checked that in the model specs.

Consider using [FactoryBot](https://github.com/thoughtbot/factory_bot)'s `build_stubbed` method instead of `create`, for example, or RSpec `stubs` and `doubles`.

I would argue that event some end-to-end-ish tests, like controller specs should only test that messages are sent correctly; in other cases a cucumber scenario might already fulfill the same objective.



---
Ashley:  Here's a really good list of testing guidelines from EvilMartians:  https://github.com/evilmartians/terraforming-rails/blob/master/guides/flaky.md
- perhaps we can list some of the main guides that we also should use as well as point to it as 'further reading' or another resource
