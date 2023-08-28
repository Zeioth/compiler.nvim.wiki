## Available options
Here I explain what every option of the compiler does for Kotlin.

![screenshot_2023-08-27_14-38-26_009440025](https://github.com/Zeioth/compiler.nvim/assets/3357792/ad8397ab-0210-4a70-93b9-600df2deb8a8)

| compiler option | description |
|--|--|
| `1 - Build and run program` | Generates a class per file in `./bin` and run `./bin/MainKt.class` |
| `2 - Build program` | Generates a class per file in `./bin` |
| `3 - Build program and package as .jar` | Generates `./bin/MainKt.jar`. Use it when you want to distribute your application. |
| `4 - Run program` | Runs `./bin/MainKt.jar` |
| `5 - Build solution` | [Read the wiki](https://github.com/Zeioth/Compiler.nvim/wiki/solution-examples) to know how solutions work. You can find a Kotlin example `.solution.toml` [here](https://github.com/Zeioth/compiler.nvim/blob/main/tests/examples/kotlin/solution/.solution.toml). |
| `6 - Android studio build and install apk (adb)` | Uses adb to build and install the apk in your android smartphone. Note this will only work if adb is properly configured. |
| `7 - Android studio build and install apk` | Generate apk in your computer. |
| `8 - Run REPL` | Run the kotlin REPL |

## Using a virtual machine
You can leverage `.solution.toml` to generate a APK and run it on a virtual machine when working with an Android Studio project.

`This section is currenly WIP`

## Working with Android Studio projects
Android studio projects don't have a deterministic `entry_point` file. This means for real world projects you will have to create a `.solution.toml` file in your project root directory. Check [how to create a solution file](https://github.com/Zeioth/Compiler.nvim/wiki/solution-examples). You can find a example kotlin solution file [here](https://github.com/Zeioth/compiler.nvim/blob/main/tests/examples/kotlin/solution/.solution.toml). Modify the solution file as you need, `:cd` the root directory, and you will be able to run all compiler.nvim commands correctly.

## Working with Maven/Grapl projects
Same as the former.