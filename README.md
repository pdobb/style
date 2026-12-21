# Style

Shared [RuboCop](https://github.com/rubocop/rubocop) configuration for [pdobb](https://github.com/pdobb)'s Ruby gems and Rails apps.


## Usage

Apps are expected to inherit this config from GitHub, directly, instead of via `inherit_gem`.

See: [RuboCop inheritance](https://docs.rubocop.org/rubocop/latest/configuration/inheritance.html).

### Rails

Add this to the project's `.rubocop.yml`. Load plugins in the project.

```yaml
plugins:
  - rubocop-rails
  - rubocop-minitest
  - rubocop-performance
  - rubocop-rake

inherit_from:
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/base.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/bundler.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/layout.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/lint.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/metrics.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/minitest.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/naming.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/performance.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/rails.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/style.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/rails/thread_safety.yml
```

### Gems

```yaml
plugins:
  - rubocop-minitest
  - rubocop-performance
  - rubocop-rake

inherit_from:
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/base.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/bundler.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/gemspec.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/layout.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/lint.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/metrics.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/minitest.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/naming.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/performance.yml
  - https://raw.githubusercontent.com/pdobb/style/main/rubocop/gems/style.yml
```

## License

The MIT License. See [LICENSE.txt](LICENSE.txt).
