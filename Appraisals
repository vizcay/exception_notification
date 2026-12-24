# frozen_string_literal: true

appraise 'rails5_0' do
  gem 'rails', '~> 5.0.0'
  # Newer versions of these gems still install on Ruby 2.4 but break at runtime.
  gem 'loofah', '< 2.21'
  gem 'minitest', '< 5.11'
  gem 'term-ansicolor', '< 1.8'
end

rails_versions = ['~> 5.2.0', '~> 6.0.0', '~> 6.1.0', '~> 7.0.0']

rails_versions.each do |rails_version|
  appraise "rails#{rails_version.slice(/\d+\.\d+/).tr('.', '_')}" do
    gem 'rails', rails_version
  end
end
