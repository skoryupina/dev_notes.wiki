## Different types of profiles
* per project: defined in pom itself (pom.xml)
* per user: defined in maven-settings (%USER_HOME%/.m2/settings.xml)
* global: global maven-settings (%MAVEN_HOME%/conf/settings.xml)
* profile descriptor: a descriptor located in project basedir (profiles.xml)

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
## Customizing POM according to profile
