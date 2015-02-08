## Coffee-Script error when running app with new controller

* `TypeError: Object doesn't support this property or method (in c:/RailsInstaller/Ruby2.0.0/lib/ruby/gems/2.0.0/gems/turbolinks-2.5.3/lib/assets/javascripts/turbolinks.js.coffee)`

* Add `gem 'coffee-script-source', '1.8.0'` to the `Gemfile` then run `bundle update coffee-script-source`
