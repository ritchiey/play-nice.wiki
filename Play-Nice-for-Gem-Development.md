Your Gemfile probably contains a line with:

    gemspec

to include the development dependencies from your gemspec.

This will make the default Gemfile.local cause `bundle install` to fail because it's trying to find the gemspec relative to the Gemfile.local. To fix this, replace the line:

    instance_eval(File.read(File.dirname(__FILE__) + "/../Gemfile"))

with:

    gemspec path: '../'

