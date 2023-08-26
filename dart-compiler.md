[Compiler.nvim](https://github.com/Zeioth/compiler.nvim) uses the same adapter for Dart/Flutter.

## Dart
`Dart` can be `interpreted` or `compiled`.

## Flutter
* Flutter can `Run program (flutter)`. This is the main option you are gonna use during development.
* You can also `Build for linux (flutter)`, `Build for android (flutter)`, `Build for ios (flutter)`, and `Build for web (flutter)`.

## Considerations when compiling flutter
To be able to compile flutter you must

* Initialize your application with `flutter create`
* Make sure you have `project_dir/pubspec.yaml`
* Make sure your flutter code is inside `project_dir/lib/`

Now you can run `Run program (flutter)`.

## Where are the output files
We follow Google conventions for Dart/Flutter project structure.

* When you run build on flutter, the output files will be on `./build`.
* When you compile dart, the output files will be on `./bin`.

## Considerations when targeting evil corporation apple
Evil corporation apple private all users from compiling Flutter unless you pay them first, due to legal disputes of said corporation.