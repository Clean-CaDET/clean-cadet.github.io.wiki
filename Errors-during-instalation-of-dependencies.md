If you're having troubles installing dependencies, try some of these things:

## Update RubyGem

Update RubyGem via:  
```shell script
$ sudo gem update --system
```  

If execution of the command above produces error, it's due bug that RubyGem 3.1.4 has with Ubuntu. This bug can be bypassed by installing RubyGem 3.1.3 via:  
```shell script
$ sudo gem update --system 3.1.3 
```  
After the commannd is executed, try installing dependencies again.

## Gemspec

Create `airspace-jekyll.gemspec` file in root of the repository with following content:  
```ruby
# coding: utf-8

Gem::Specification.new do |spec|
  spec.name          = "airspace-jekyll"
  spec.version       = "0.1.0"
  spec.authors       = ["ndrewtl"]
  spec.email         = ["ndrewtl@users.noreply.github.com"]

  spec.summary       = %q{A port of ThemeFisher's Airspace theme. https://github.com/themefisher/airspace-free-html5-agency-template}
  spec.homepage      = "http://example.com"
  spec.license       = "MIT"

  spec.files         = `git ls-files -z`.split("\x0").select { |f| f.match(%r{^(_layouts|_includes|_sass|LICENSE|README)/i}) }

  spec.add_development_dependency "jekyll", "~> 3.8.5"
  spec.add_development_dependency "bundler", "~> 2.1.4"
  spec.add_development_dependency "rake", "~> 12.3.1"
end
```

After the file is created, try installing dependencies again.



