# Licenses

In a Pentaho Maven project, license information needs to be presented in two ways. The first way is in the project's pom file. The second way is in a LICENSE.txt file. Both of these elements must be present in a Maven based project. 

# Licenses in the POM

From: https://maven.apache.org/pom.html#Licenses

Licenses are legal documents defining how and when a project (or parts of a project) may be used. Note that a project should list only licenses that may apply directly to this project, and not list licenses that apply to this project's dependencies. Maven currently does little with these documents other than displays them on generated sites. However, there is talk of flexing for different types of licenses, forcing users to accept license agreements for certain types of (non open source) projects.

* name, url and comments: are self explanatory, and have been encountered before in other capacities. The fourth license element is:
* distribution: This describes how the project may be legally distributed. The two stated methods are repo (they may be downloaded from a Maven repository) or manual (they must be manually installed).

The EE parent pom also has a Pentaho <license/> element which attributes the Pentaho Proprietary license to any project which uses this parent.

https://github.com/pentaho/maven-parent-poms/blob/master/pentaho-ee-parent-pom/pom.xml#L23

## Apache 2.0
    <licenses>
      <license>
        <name>Apache License, Version 2.0</name>
        <url>https://www.apache.org/licenses/LICENSE-2.0.txt</url>
        <distribution>repo</distribution>
      </license>
    </licenses>

## LGPL 2.1
    <licenses>
      <license>
        <name>GNU Lesser General Public License, Version 2.1</name>
        <url>https://www.gnu.org/licenses/old-licenses/lgpl-2.1.txt</url>
        <distribution>repo</distribution>
      </license>
    </licenses>

## LGPL 3.0
  <licenses>
    <license>
      <name>GNU Lesser General Public License, Version 3.0</name>
      <url>https://www.gnu.org/licenses/lgpl-3.0.txt</url>
      <distribution>repo</distribution>
    </license>
  </licenses>

## MIT
    <licenses>
      <license>
        <name>The MIT License</name>
        <url>http://www.opensource.org/licenses/mit-license.php</url>
        <distribution>repo</distribution>
      </license>
    </licenses>
## Mozilla
    <licenses>
      <license>
        <name>Mozilla Public License, Version 1.1</name>
        <url>https://www.mozilla.org/media/MPL/1.1/index.txt</url>
        <distribution>repo</distribution>
      </license>
    </licenses>

# LICENSE.txt
Another way license information needs to be presented is with the inclusion of a LICENSE.txt file. 

In the case of a project which does not contain any sub-modules, the appropriate LICENSE.txt file must exist in the root of the project.
The LICENSE.txt file should contain a full copy of the applicable license (Apache 2.0, LGPL 2.1, etc.).

When a project contains sub-modules, the following rules apply:
* When all of the sub-modules of a project have the same LICENSE applied, it is acceptable to only have a LICENSE.txt file in the project's root. This file contains the full copy of the applicable license. It is implied that all sub-modules inherit the same license.
* If even just one sub-module of a project has a different license than the others, then all sub-modules must contain their own LICENSE.txt for clarity.
* In the case of a project with multiple sub-projects of differing licenses, there should be a LICENSE_INFO.txt file at the root level. 
  * This file should reference all the licenses of the sub-projects. 
  * Each sub-module should be named, along with the license type. There should also be a link to that module's LICENSE.txt file in the repository.

## pentaho-platform LICENSE_INFO.txt example:
    api - LGPL v2.1 - https://raw.githubusercontent.com/pentaho/pentaho-platform/master/api/LICENSE.txt
    core - GPL v2 - https://raw.githubusercontent.com/pentaho/pentaho-platform/master/core/LICENSE.txt
    extensions - GPL v2 - https://github.com/pentaho/pentaho-platform/raw/master/extensions/LICENSE.txt
    repository - GPL v2 - https://github.com/pentaho/pentaho-platform/raw/master/repository/LICENSE.txt
    scheduler - GPL v2 - https://github.com/pentaho/pentaho-platform/raw/master/scheduler/LICENSE.txt
    user-console - GPL v2 - https://github.com/pentaho/pentaho-platform/raw/master/user-console/LICENSE.txt

## License Maven Plugin
For a standard open-source license, you can use the [license-maven-plugin](http://www.mojohaus.org/license-maven-plugin) to generate one for you (change the license year & name to suit your needs).

    $ mvn license:update-project-license -Dlicense.licenseName=apache_v2

These are the **known** licenseNames made available by the license plugin:

* **agpl_v3** : GNU Affero General Public License (AGPL) version 3.0
* **apache_v2** : Apache License version 2.0
* **bsd_2** : BSD 2-Clause License
* **bsd_3** : BSD 3-Clause License
* **cddl_v1** : COMMON DEVELOPMENT AND DISTRIBUTION LICENSE (CDDL) Version 1.0
* **epl_only_v1** : Eclipse Public License - v 1.0
* **epl_v1** : Eclipse Public + Distribution License - v 1.0
* **eupl_v1_1** : European Union Public License v1.1
* **fdl_v1_3** : GNU Free Documentation License (FDL) version 1.3
* **gpl_v1** : GNU General Public License (GPL) version 1.0
* **gpl_v2** : GNU General Public License (GPL) version 2.0
* **gpl_v3** : GNU General Public License (GPL) version 3.0
* **lgpl_v2_1** : GNU General Lesser Public License (LGPL) version 2.1
* **lgpl_v3** : GNU General Lesser Public License (LGPL) version 3.0
* **mit**: MIT-License

# License Headers
All source code files need to have license information presented in the header.

* License headers have to match the license presented in the LICENSE.txt located in the root of the module
