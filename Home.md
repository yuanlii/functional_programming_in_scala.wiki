## General Usage with Scala and Eclipse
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
source file usually located under src/scala/...;
root folder means the folder level that stores build.sbt;

* Under project, right click "new" -> create new scala worksheet, can run and ctrl + s (save) each time to re-run the codes (from lecture videos)
* can also edit directly in .scala file, and in terminal cd to root directory, and run the test
```
$ sbt
> test
```

### Sbt Functions
1. each time create a new .scala file under main-scala folder, need to "compile" inside sbt shell
2. if make any changed to sbt file, need to cd to sbt shell, and "reload" - "compile" again
3. within sbt shell, enter "console" will go inside scala shell
```
scala >
```
4. execution related to sbt file: 
First need to cd to root directly, then go inside sbt shell:
```
$ sbt
```
* run -> run the .scala file under main-scala folder
* test -> run the test file within test folder (initially when creating scala project, will automatically generate main folder and test folder); each time when new test cases are added, then run "test" in sbt shell, it will run newly added test cases automatically
* reload -> refresh project model; next time run tasks, it will automatically download new dependencies added to build.sbt 

### Using Plugins
create a new file called "plugins.sbt" and put under "project" folder
* pay attention to the scalastyle version, need to use the most updated version (check official website)

### Others 
Commands to quit scala shell:
```
scala > :q 
```
Good habit, inside workspace, can create a new "directory" to store all pertaining files and materials (in lecture, call it "week1"; good to keep things organized)
