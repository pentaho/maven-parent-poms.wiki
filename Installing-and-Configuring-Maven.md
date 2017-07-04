Browse to https://maven.apache.org/download.cgi and download and install the latest Maven binary for your platform.

### WARNING! As of MAR 1st, 2016, the build machines are using version 3.3.3 of Maven. If you want to play it safe, you may want to specifically install that version. However, if the buildteam finds, or is notified of, a bugfix or feature enhancement, they may move to a more recent version without notice. Ask if in doubt.


After Maven has been installed. Issue the following at a command line:
```
mvn initialize
```

This should respond with something similar to the following:
```
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Building Maven Default Project
[INFO] task-segment: [initialize]
[INFO] ------------------------------------------------------------------------
[INFO] No goals needed for project - skipping
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESSFUL
[INFO] ------------------------------------------------------------------------
[INFO] Total time: < 1 second
[INFO] Finished at: Tue Mar 01 12:30:50 EST 2016
[INFO] Final Memory: 2M/30M
[INFO] ------------------------------------------------------------------------
```

That unto itself is not particularly interesting. However, this command should have created a directory named .m2 in your home directory. This directory will contain the local repository that Maven will download and install artifacts to. Local builds will check this repository first for release versions of artifacts before attempting to download them from remote repositories.

By default, Maven will attempt to use “Maven Central” to resolve all artifacts. A clear sign that your builds are using Maven Central as the remote repository is if you see downloads initiated from https://repo.maven.apache.org/maven2

Pentaho does not release artifacts to Maven Central. Therefore, anyone wanting to build a Pentaho Maven project will need to add a reference to our repository to their Maven config. The Maven config file is called settings.xml. We have two recommended base configurations, depending on whether you are an active contributor or whether you just want to resolve Pentaho artifacts for your our custom plugins and such.

# Recommended Active Contributing Developer settings.xml
Source:  https://github.com/pentaho/maven-parent-poms/blob/master/maven-support-files/settings.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
 
  <!-- 
    This is the recommended settings.xml for development of Pentaho projects.  It is recommended that community members
    doing active development of other non-Pentaho related projects in Maven consider using the community-settings.xml as
    their settings.xml, or some similar strategy.
 
    You should copy this file to your ~/.m2 directory and save it as settings.xml
 
    You will be unable to resolve anything with this Maven config without specifying an environment variable of
    "pentaho.resolve.repo".  Since every Maven execution will include anything defined in the MAVEN_OPTS environment variable,
    we recommend adding pentaho.resolve.repo to your MAVEN_OPTS, as a convenience, like so:
 
    MAVEN_OPTS=-Dpentaho.resolve.repo=http://nexus.pentaho.org/content/groups/omni
 
    If you have added new dependencies to a project, you should try running them locally against the approved
    component repository.  New components will not be accepted into a build until being properly vetted for license and
    security concerns.
 
    Since you have probably already resolved everything you need locally to build, the most effective way to validate a build
    against the approved repo is to define a temporary local repo just for the project build.  You might consider creating
    that in the target directory like so:
 
    mvn -Dpentaho.resolve.repo=http://nexus.pentaho.org/content/groups/approved -Dmaven.local.repo=${PWD}/target/repository install
 
    Keep in mind that you cannot clean the repository you are using during a clean, you will get failures to remove oro artifacts.
    You should do a simple clean without the system properties noted.  e.g.  mvn clean
 
    The Maven dependency management strategy is documented at
    http://iwiki.pentaho.com/display/ENGOPS/Maven+POM+Dependency+Management
 
    For new component submissions, please see: http://wiki.pentaho.com/pages/viewpage.action?pageId=25048641
  -->
 
  <mirrors>
    <mirror>
      <id>pentaho.resolve.repo</id>
      <url>${pentaho.resolve.repo}</url>
      <mirrorOf>!plugins,*</mirrorOf>
    </mirror>
  </mirrors>
 
  <profiles>
    <profile>
      <id>central</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <repositories>
        <repository>
          <id>central</id>
          <name>Pentaho Repo</name>
          <url>${pentaho.resolve.repo}</url>
          <releases>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
          </releases>
          <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
          </snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>plugins</id>
          <name>Pentaho Plugin Repo</name>
          <url>http://nexus.pentaho.org/content/groups/omni</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
 
</settings>
```

# Recommended Custom Community Developer settings.xml
Source:  https://github.com/pentaho/maven-parent-poms/blob/master/maven-support-files/community-settings.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
 
  <!-- 
    This is the recommended settings.xml for community development of Pentaho projects.  This configuration is designed
    for those that only engage in Pentaho related project development part time, and don't want to rely on the Pentaho's
    repositories for development of other projects.  Those doing Pentaho related development full-time are encouraged to
    use the development-settings.xml file as their settings.xml.
     
    You should copy this file to your ~/.m2 directory and save it as settings.xml
     
    This configuration will override the default central mirror of all with a mirrorOf that will only look to Maven
    Central for artifacts not found in the Pentaho repository.
  -->
 
 
  <mirrors>
    <mirror>
      <id>central</id>
      <url>http://repo.maven.apache.org/maven2</url>
      <mirrorOf>!pentaho-repo,!pentaho-plugins,*</mirrorOf>
    </mirror>
  </mirrors>
 
  <profiles>
    <profile>
      <id>pentaho-repos-profile</id>
      <activation>
        <activeByDefault>true</activeByDefault>
      </activation>
      <repositories>
        <repository>
          <id>pentaho-repo</id>
          <name>Pentaho Repo</name>
          <url>http://nexus.pentaho.org/content/groups/omni</url>
          <releases>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
          </releases>
          <snapshots>
            <enabled>true</enabled>
            <updatePolicy>always</updatePolicy>
          </snapshots>
        </repository>
      </repositories>
      <pluginRepositories>
        <pluginRepository>
          <id>pentaho-plugins</id>
          <name>Pentaho Plugin Repo</name>
          <url>http://nexus.pentaho.org/content/groups/omni</url>
        </pluginRepository>
      </pluginRepositories>
    </profile>
  </profiles>
 
</settings>
```
