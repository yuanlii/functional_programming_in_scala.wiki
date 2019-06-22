Q: fail to import sbt project from Eclipse?

Took me a re-read of the instructions to find this. Before you can import it to Eclipse, you need to run `sbt eclipse` inside the project's main directory. This creates the various dot-files that Eclipse looks for to identify an existing project.