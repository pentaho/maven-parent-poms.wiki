## Project Directory Layout
* The primary folder division of a project is done at the root folder by assemblies, api and impl
  * **assemblies**: if the project does any composition of artifacts, then this should be done in projects inside the assemblies folder / project.
  * **api**: We should always have an api project separated from the implementation.
    * _Considerations_: If there isn’t a clear separation of api from implementation, one will not be created during the mavenization process with everything going in the **impl** folder.
  * **impl**: Where the actual code implementation projects are stored
    * _Considerations_: If there is no **api** and there is only one module other than **assemblies**, it is acceptable for the sake of simplicity that instead of **impl** there is a **core** folder or similar being that the single place where the code for the project exists.

**Multi module project example:**
```
project
├── api
│   ├── api-module-1
│   └── api-module-2
├── assemblies
│   ├── feature
│   ├── plugin
│   └── standalone
└── impl
    ├── impl-module-1
    └── impl-module-2
```

**Simple project example:**
```
project
├── assemblies
│   ├── feature
│   ├── plugin
│   └── standalone
└── core
```

## Module Directory Layout
* A module should follow [Maven's Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
* We defined the following locations for javascript (code, test, build configuration and test configuration)
  * **src/main/javascript/**
  * **src/main/config/javascript/**
  * **src/test/javascript/**
  * **src/test/config/javascript/**

* I18N should be located in:
  * **src/main/resources/i18n/**

* Resources
  * **src/main/resources-filtered/**
  * **src/main/resources/** (These resources are not filtered)

* OSGI related folders
  * **src/main/resources/META-INF/js/**
  * **src/main/resources/OSGI-INF/blueprint/**
  * **assemblies/MyAssembly/src/main/feature/feature.xml**