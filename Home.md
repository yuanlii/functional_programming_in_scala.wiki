All materials are stored in directory "~/workspace/progfun/".

### Import project in Eclipse
In terminal, cd to root folder, and run
```
$ sbt eclipse 
```
or
```
$ sbt 
> eclipse 
```

before opening eclipse, and import:
File -> Import -> General -> import from existing project

### Scala files
scala project follow maven structure;
source file usually located under src/scala/...
* Under project, right click "new" -> create new scala worksheet, can run and ctrl + s (save) each time to re-run the codes (from lecture videos)
* can also edit directly in .scala file, and in terminal cd to root directory, and run the test
```
$ sbt
> test
```



