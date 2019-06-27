#### [Standard Directory and Package Layout]()

GWT projects are overlaid onto Java packages such that most of the configuration can be inferred from the classpath and the module definitions.

![](http://www.gwtproject.org/doc/latest/images/DevGuideDirectoriesPackageConventions.png)

#### GWT standard package layout

For example, all the files for the “DynaTable” sample are organized in a main project directory also called “DynaTable”.

 * Java source files are in the directory: `DynaTable/src/com/google/gwt/sample/dynatable`
 * The module is defined in the XML file: `DynaTable/src/com/google/gwt/sample/dynatable/DynaTable.gwt.xml`
 * The project root package is: `com.google.gwt.sample.dynatable`
 * The logical module name is: `com.google.gwt.sample.dynatable.DynaTable`

---

#### `<module>.gwt.xml` [module configuration](http://www.gwtproject.org/doc/latest/DevGuideOrganizingProjects.html#DevGuideModules).

Individual units of GWT configuration are called modules. A module bundles together all the configuration settings that your GWT project needs:

 * inherited modules
 * an entry point application class name; these are optional, although any module referred to in HTML must have at least one entry-point class specified
 * source path entries
 * public path entries
 * deferred binding rules, including property providers and class generators
Modules are defined in XML and placed into your project’s package hierarchy. Modules may appear in any package in your classpath, although it is strongly recommended that they appear in the root package of a standard project layout.

---

[GWT-Ext Release Notes](http://gwt-ext.com/release_notes.html)

> Maven Plugin for GWT 

 * [Basic usage](https://tbroyer.github.io/gwt-maven-plugin/usage.html)
 * [Lifecycles and Packagings](https://tbroyer.github.io/gwt-maven-plugin/lifecycles.html)
 * [Plugin Documentation](https://tbroyer.github.io/gwt-maven-plugin/plugin-info.html)

> Apache Maven Project
 * Introduction to the [Standard Directory Layout](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
 * Introduction to [Build Profiles](https://maven.apache.org/guides/introduction/introduction-to-profiles.html)