* A module should follow [Maven's Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
* The primary folder division of a project is done at the root folder by assemblies, api and impl
  * assemblies: if the project does any composition of artifacts, then this should be done in projects inside the assembly folder / project.
  * api: We should always have an api project separated from the implementation.
    * Mavenization process considerations: If there isn’t a clear separation of api from implementation, one will not be created during the mavenization process with everything going in the impl folder.
  * impl: Where the actual code implementation projects are stored
* We defined the following locations for javascript (code, test, build configuration and test configuration)
  * xxx/src/main/javascript
  * xxx/src/main/config/javascript/
  * xxx/src/test/javascript
  * xxx/src/test/config/javascript
* I18N should be located in:
  * xxx/src/main/resources/i18n
* Resources
  * src/main/resources-filtered : Resources to be filtered
  * src/main/resources : These resources are not filtered
* OSGI related folders
  * src/main/resources/META-INF/js
  * src/main/resources/OSGI-INF/blueprint
  * assemblies/MyProj/src/main/feature/feature.xml