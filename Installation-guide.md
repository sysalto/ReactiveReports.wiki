Reactive Reports is a framework written in Scala, with Java implementation. It can be easily used from anywhere where Java is used.

Minimum JDK supported by library is JDK1.6, but this one does not have Akka support.
To use with Jdk1.6, you have to use these Maven dependencies:
* `reactivereports-core_2.11`
* `reactivereports-pdf-render_2.11`

For using with JDK >=8 or Scala, please use:
* `reactivereports-core_2.12`
* `reactivereports-pdf-render_2.12`

For using with Akka (needs JDK >= 8) :
* `reactivereports-core-akka_2.12`

This framework accepts the following input: 
 * Akka streams
 * Java/Scala array of objects 
 * Database resultsets

If the input is a web service, Akka will provide the best results.
For the same input, you can generate multiple reports.
The report is written only in code giving a great flexibility.
Internally, the framework uses a paginated memory. By default, pagination is provided by RocksDb, but it can by easily setup in constructor for any other provider. It means that it can process an input of any size. 
The limit is however the Hard Disk available space, where the memory is paginated. It was tested with tens of millions of records with very low memory footprint. 

The framework has an open plugin architecture. We built a PDF render from scratch.
We plan to add in the future an HTML render plugin.

## Using Reactive Reports in Java
The common way to use it is to create a Maven project and add the folowing dependencies:
* `reactivereports-core_2.11`
* `reactivereports-pdf-render_2.11`  or 2.12 for JDK >= 8.

## Using Reactive Reports in Scala
  
Add the following lines to `build.sbt`:
```
libraryDependencies += "com.github.sysalto" %% "reactivereports-core" % "1.0.0",
libraryDependencies += "com.github.sysalto" %% "reactivereports-core-akka" % "1.0.0",
libraryDependencies += "com.github.sysalto" %% "reactivereports-pdf-render" % "1.0.0"
```