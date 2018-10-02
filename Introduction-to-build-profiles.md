## Different types of profiles
* per project: defined in pom itself `(pom.xml)`
* per user: defined in maven-settings `(%USER_HOME%/.m2/settings.xml)`
* global: global maven-settings `(%MAVEN_HOME%/conf/settings.xml)`
* profile descriptor: a descriptor located in project basedir `(profiles.xml)`

## Details on profile activation 
`-P` comma-delimited
`mvn groupId:artefactId:goal -P profile-1,profile-2`

Profiles can be activated in the Maven settings
```
<settings>
   <activationProfiles>
      <activareProfile>profile-1</...>
   </activationProfiles>
</settings>
```

Profile contains settings, which will be added to the main settings or substitute them. 
Build portability - how is it easy take project and build in different environment. Profiles are there to help you ensure your project will build in a variety of environments: developer's machine, CI server.
They weren't intended to help you build variant artefacts from the same project, nor inject run-time configuration into your process.

## Customizing POM according to profile
Get active profiles:
````
mvn help:active-profiles
````
## Maven verbosity
Log level. Helps to diagnose a problem.
```
-e, --errors
-x, --debug
-q, -quiet
```
Profile
|__id
|__activation

## Optimising and Refactoring POM
pom cleanup => looking for repetition within a pom.

Find all dependences, used in more than one project, and move them up to the parent pom's dependency management solution.

*Dependency Management*
Here we put common dependences and set up them. After that in child pom set up groupId and artefactId will only be needed.
Most complex maven multimodule projects tend to define all versions in the top level top.
We can manage the plugin configuration it the top level pom.

`<pluginManagement>...</pluginManagement>`

Dealing with Failure
```
-fae, --fail-at-end (only fail build afterwards)
-ff, --fail-fast (stop at first fail) - default
-fn, --fail-never (never fail the build)
```
## Properties for database
```
<database.driver.Classname>
<database.url>
```

## Defining a system property
`-D, --define <arg>`
`-P, --activate-profiles <arg>`

## Depending on classifier artifact
```
<dependency>
   <groupId>
   <artefactId>
   <version>
   <classifier>
```
