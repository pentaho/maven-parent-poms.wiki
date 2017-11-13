## Pentaho Maven Projects
Here you can find information on the current status of [Pentaho's "mavenization"](http://jira.pentaho.com/browse/BACKLOG-11467) effort. Please make sure to follow the [standards and guidelines](https://github.com/pentaho/pentaho-coding-standards/wiki) when converting projects so that we can keep our codebase as consistent as possible.

## The Parent Poms
The parent poms will do a great deal of the leg-work to accomplish the basics of your build.  When choosing a parent pom version, please consult the latest release tag at https://github.com/pentaho/maven-parent-poms and/or  https://github.com/pentaho/maven-parent-poms-ee

The structure of the parent poms is this:
```
       pentaho-parent-pom
               |
     pentaho-ce-parent-pom
               |
   pentaho-ce-jar-parent-pom
               |
  pentaho-ce-bundle-parent-pom
```

### [pentaho-parent-pom](https://github.com/pentaho/maven-parent-poms/blob/master/pom.xml)
This pom is not meant to be used directly.  It contains much of what may be needed in both the Community Edition (ce) and Enterprise Edition (ee) stacks of parent poms.

### [pentaho-ce-parent-pom](https://github.com/pentaho/maven-parent-poms/blob/master/pentaho-ce-parent-pom/pom.xml)
```
<parent>
  <groupId>org.pentaho</groupId>
  <artifactId>pentaho-ce-parent-pom</artifactId>
  <version>2.0.4</version>
</parent>
```
Used primarily for ce assemblies

### [pentaho-ce-jar-parent-pom](https://github.com/pentaho/maven-parent-poms/blob/master/pentaho-ce-parent-pom/pentaho-ce-jar-parent-pom/pom.xml)
```
<parent>
  <groupId>org.pentaho</groupId>
  <artifactId>pentaho-ce-jar-parent-pom</artifactId>
  <version>2.0.4</version>
</parent>
```
Used primarily for ce jar artifacts and bundles without Javascript

### [pentaho-ce-bundle-parent-pom](https://github.com/pentaho/maven-parent-poms/blob/master/pentaho-ce-parent-pom/pentaho-ce-jar-parent-pom/pentaho-ce-bundle-parent-pom/pom.xml)
```
<parent>
  <groupId>org.pentaho</groupId>
  <artifactId>pentaho-ce-bundle-parent-pom</artifactId>
  <version>2.0.4</version>
</parent>
```
Used primarily for ce bundles that contain Javascript
