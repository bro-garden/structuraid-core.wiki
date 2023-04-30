We are building 2 different kinds of documentation
- Gem API Docs
- System guides / Technical wiki

# Gem API Docs

We are using `yard` to document the functionality of each abstraction in the code. You can find here the latest published documentation
https://rubydoc.info/github/PradaIng/structuraid-core/main

To expand this documentation during the development of new features, you need to add/modify the comments on top of each class, module and method definition. The comment must be written in RDoc format. You can read this guide to learn how to use it 
https://rubydoc.info/gems/yard/file/docs/GettingStarted.md#documenting-custom-dsl-methods

Also, you can run the `yard server -r` command to run up a local server where the documentation can be previewed.

# System guides / Structural engineering wiki

This wiki will cover the documentation of the systems built in this gem. These will be less specific than the gem API docs and will cover more information at the software architecture level, or at the structural engineering level.

https://github.com/PradaIng/structuraid-core/wiki