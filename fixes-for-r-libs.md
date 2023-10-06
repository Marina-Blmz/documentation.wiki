## error with package `venneuler` on MACos

`library(venneuler)
Loading required package: rJava
The operation couldn’t be completed. Unable to locate a Java Runtime.
Please visit http://www.java.com for information on installing Java.

Error: package or namespace load failed for ‘rJava’:
 .onLoad failed in loadNamespace() for 'rJava', details:
  call: fun(libname, pkgname)
  error: JVM could not be found
Error: package ‘rJava’ could not be loaded
In addition: Warning messages:
1: package ‘venneuler’ was built under R version 4.1.2 
2: In system("/usr/libexec/java_home", intern = TRUE) :
  running command '/usr/libexec/java_home' had status 1
3: In fun(libname, pkgname) :
  Cannot find JVM library 'NA/lib/server/libjvm.dylib'
Install Java and/or check JAVA_HOME (if in doubt, do NOT set it, it will be detected)`

# solution:
1. downloading Java from: 
https://www.java.com/en/download/

(There was another download page, but it required an Oracle login.)
2. in R
`install.packages("rJava")
library(rJava)`

# after this everything works