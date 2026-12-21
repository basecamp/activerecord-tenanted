# frozen_string_literal: true

source "https://rubygems.org"

gemspec

gem "rails", github: "rails/rails", branch: "main"

group :development, :test do
  gem "appraisal", "2.5.0", require: false
  gem "debug", "1.11.2"
  gem "minitest", "6.1.0"
  gem "minitest-mock", "5.27.0"
  gem "minitest-parallel_fork", "2.1.1", require: false
  gem "msgpack", "1.8.7"
  gem "sqlite3", "2.10.2"
end

group :rubocop do
  gem "rubocop-minitest", "0.41.0", require: false
  gem "rubocop-packaging", "0.6.0", require: false
  gem "rubocop-performance", "1.27.0", require: false
  gem "rubocop-rails", "2.38.0", require: false
  gem "rubocop-rake", "0.7.1", require: false
end

# dependencies needed by the test/smarty integration tests
# Chrome 158+ rejects the "*" origin that capybara 3.40.0 passes to Storage.clearDataForOrigin in
# reset!. Use the upstream fix until a release carries it: https://github.com/teamcapybara/capybara/pull/2868
gem "capybara", github: "teamcapybara/capybara", ref: "2171fc39b83c8711bd7d9db84785e729f4c5f466"
gem "importmap-rails"
gem "jbuilder"
gem "propshaft"
gem "puma", ">= 5.0"
gem "selenium-webdriver"
gem "solid_cable"
gem "solid_cache"
gem "solid_queue"
gem "stimulus-rails"
gem "tailwindcss-rails"
gem "turbo-rails"
