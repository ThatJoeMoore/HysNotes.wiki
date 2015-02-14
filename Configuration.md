Most of the time, the output of this generation is more than sufficient. However, maybe you want it to be special. Maybe
you don't like my auto-generated command names. Maybe you want things to live in a different package.  Well, we can do that!

##Configuration Levels
There are three levels at which you can configure the output from the processor: package, class, and method. Each level will override the settings of its more-generic counterpart, i.e, class settings override package ones and methods override classes and packages.

###Package
You can set up default values at a package level with [@HysDefaults](../blob/master/annotations/src/main/java/com/thatjoemoore/hystrix/annotations/HysDefaults.java).
The processor searches for @HysDefaults starting at the package of the annotated class and moving up the package tree, stopping when it finds a package-info.class with the annotation. If the annotated package is not the same one the annotated class is in, it will only be used if the `inherited` property of @HysDefaults is `true`, which is the default.

###Class
You've already seen [@HysCommands](../blob/master/annotations/src/main/java/com/thatjoemoore/hystrix/annotations/HysCommands.java) being used to tell the processor to generate commands, but it is also used to configure those commands.  These settings override the package-level ones, and offer several more options.

###Method
The method-level [@HysCommand](../blob/master/annotations/src/main/java/com/thatjoemoore/hystrix/annotations/HysCommand.java) configures an individual command.

##Configuration Options

 Name            | Type    | Package? | Class? | Method? | Description
-----------------|---------|----------|--------|---------|-------------
group            | String  | Yes      | Yes    | Yes     | The [Hystrix group](https://github.com/Netflix/Hystrix/wiki/How-To-Use#CommandGroup)
threadPool       | String  | Yes      | Yes    | Yes     | 
generatedPackage | String  | Yes      | Yes    | Yes     | 
generateFacade   | Boolean | Yes      | Yes    | No      | 
commandPrefix    | String  | No       | Yes    | No      | 
facadeClass      | String  | No       | Yes    | No      | 
commandName      | String  | No       | No     | Yes     | 

