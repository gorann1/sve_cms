# frozen_string_literal: true

source 'https://rubygems.org'

# Bundle Core
gem 'rails', '~> 8.1.3'
gem 'propshaft'
gem 'pg', '~> 1.1'
gem 'puma', '>= 5.0'
gem 'jbuilder'
gem 'bcrypt'

# App
gem 'inertia_rails', '~> 3.20'
gem 'dotenv-rails'
gem 'interaktor'
gem 'ostruct'
gem 'pundit'
gem 'solid_cache'
gem 'solid_queue'
gem 'solid_cable'

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem 'tzinfo-data', platforms: %i[windows jruby]

# Deployment
gem 'kamal', require: false
gem 'thruster', require: false

# Misc
gem 'active_model_otp'
gem 'email_validator'

group :development, :test do
  gem 'debug'

  # Testing
  gem 'rspec-rails'

  # Code Quality
  gem 'strong_migrations'
  gem 'prosopite'
  gem 'pg_query'
end
# Reduces boot times through caching; required in config/boot.rb
gem 'bootsnap', require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
gem 'image_processing', '~> 1.2'

group :development do
  gem 'foreman', require: false
  gem 'web-console'
  gem 'annotaterb'
  gem 'listen'
  gem 'prism'

  # Code Quality
  gem 'database_consistency', require: false
  gem 'rails_best_practices', require: false
  gem 'rubocop-shopify', require: false
  gem 'rubocop-rails', require: false
  gem 'rubocop-performance', require: false
  gem 'rubocop-rspec', require: false
  gem 'rubocop-rspec_rails', require: false
  gem 'rubocop-factory_bot', require: false
  gem 'rubocop-obsession', require: false
  gem 'rubocop-thread_safety', require: false
  gem 'bundler-audit', require: false
  gem 'brakeman', require: false
  gem 'lefthook', require: false
  gem 'fasterer', require: false
end

group :test do
  # Testing
  gem 'factory_bot_rails'
  gem 'database_cleaner-active_record'
  gem 'faker'
  gem 'capybara'
  gem 'selenium-webdriver'
  gem 'webmock'

  # Code Quality
  gem 'simplecov'
end

gem 'vite_rails', '~> 3.10'
