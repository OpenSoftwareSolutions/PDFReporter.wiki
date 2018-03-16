# Supported Expression Languages

## JavaScript
You can use now JavaScript on Android and iOS as expression language.

## JEval
Documentation and sources are found [here](http://jeval.sourceforge.net).
The PDFReporter has extended the JEval library so that multi language can be supported and also converting of data types, since JEval passes all arguments as strings.

On how to use and write the JEval expressions this [documentation](http://sourceforge.net/projects/pdfreporter/files/Table-Content-Expressions%20with-JEval.pdf) will help you.

And all test cases (jrxml files) in PDFReporter in the project [pdfreporter-testdata](http://sourceforge.net/p/pdfreporter/code/ci/master/tree/pdfreporter-testdata/testdata/jrxml/) shows concrete usage of JEval.

## JSHuntingYard
The new expression language that will be the main expression language in PDFReporter is on [GitHub](https://github.com/OpenSoftwareSolutions/jshuntingyard) and developed by our self.

The JSHuntingYard is a lot faster then JEval and supports any object as parameter.
Take a look at the [performance measure](https://github.com/OpenSoftwareSolutions/jshuntingyard/wiki/Performance) between JEval and JSHuntingYard.
