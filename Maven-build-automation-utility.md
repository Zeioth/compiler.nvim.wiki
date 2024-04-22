You can run your `Maven` project by creating a `Makefile` like this in the working directory of your project.

```make
maven_compile_and_run:
  maven build && java com.example.Program

maven_compile:
  maven build

maven_run:
  java com.example.Program
```

Now when you open compiler.nvim it will list the options you have defined in your `Makefile`

![screenshot_2024-04-22_20-48-31_361890607](https://github.com/Zeioth/compiler.nvim/assets/3357792/7451535e-d89b-4cea-8752-50c8881fac2d)