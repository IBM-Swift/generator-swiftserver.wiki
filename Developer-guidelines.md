General guidelines for developing generator-swiftserver:

* Use the `app` sub-generator for prompting the user
* Use the `refresh` sub-generator for writing files to the destination project
* Use the Yeoman memory file system (`this.fs`, `this.copy()` and friends) to write files
* Use an absolute file path when setting the destination root with `this.destinationRoot(value)` (use `path.resolve()` if necessary)

