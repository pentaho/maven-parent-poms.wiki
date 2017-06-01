_Right now this folder only includes the [default settings.xml file](https://github.com/pentaho/maven-parent-poms/blob/master/maven-support-files/settings.xml)._

### This is the recommended settings.xml for development of Pentaho projects.

Off-site community or cloud based builds might want to try running the "central" profile (`-Dcentral`) to resolve maven plugin dependencies and transitves of maven plugins through the maven central repository instead of the Pentaho repository. This might speed up builds, but is not guaranteed to work for all projects.

**You should copy this file to your ~/.m2 directory and save it as settings.xml**

