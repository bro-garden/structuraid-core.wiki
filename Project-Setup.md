To set up this gem for local development, follow the next steps:
1. Clone this repository
```bash
git clone git@github.com:PradaIng/structuraid-core.git
```

2. `cd` to the gem folder
```bash
cd structuraid-core
```

3. Install ruby. Any version 3.x should work. We recommend to use [rbenv](https://github.com/rbenv/rbenv) to manage your ruby versions. You can follow the installation instructions on their README.
```bash
rbenv install 3.2.2
```

4. Install the project dependencies
```bash
bundle install
```

And that's it!. You can open an interactive console by running `bin/console`

## Testing

We use [rspec](https://github.com/rspec) to write unit tests. You can run the suite by executing the following command
```bash
bundle exec rspec
```

We also have [guard](https://github.com/guard/guard) set up to run specs automatically while you modify existing files or add new ones.
```bash
bundle exec guard
```