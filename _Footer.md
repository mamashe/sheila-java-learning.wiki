ISSUE # 18

1. Yes is possible to compile file and class with the same name using the public modifier.(File name:Same.java, class name: Same  with public)
2. It is also possible to compile same file and class name without the public modifier. (File name: Same2.java, class name: Same2 without public)
3. Another point is file name with different class name can also be compiled without the public modifier.(File name:Different.java, class name: Other without public)
4. But file name with different class name can not be compiled with public modifier.(File name: Different2.java, class name: Other2). It gave a compiling error which state "class Other is public and should be declared in a file name Other.java".

Inclusion: Java naming convention for file and class names with modifiers or access level must have the same names. Because as soon as public is declared in the class, it establishes a link between the file name and the class name.
I did a little experiment with a file name called "Example.java" without any class name or public and it compiled successfully. in my own findings, file names and class names are separated from each other without any compiling error but there will a relationship between the two names when public or modifiers or declared. 