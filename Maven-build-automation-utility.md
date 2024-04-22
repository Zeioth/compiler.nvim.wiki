You can run your `Maven` project by creating a `Makefile` like this in the working directory of your project.

```make
maven_build_and_run:
  maven build && java com.example.Program

maven_build:
  maven build

maven_run:
  java com.example.Program
```

Now when you open compiler.nvim it will list the options you have defined in your `Makefile`

![screenshot_2024-04-22_21-03-01_313696416](https://github.com/Zeioth/compiler.nvim/assets/3357792/093c8f2c-a06e-4b4f-aa71-428b239df1c0)
