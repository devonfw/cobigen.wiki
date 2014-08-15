## CobiGen - Code-based incremental Generator

### Preconditions
* Eclipse 4.x
* Java 7 Runtime (for starting eclipse with CobiGen). This is independent from the target version of your developed code.

### Description

CobiGen is a generic generator for coping generation tasks in Java projects.
Due to a template-based generation approach, CobiGen is able to generate any text-based documents and document fragments. All CobiGen needs is a valid input file like a Java class and templates, which specify the text to be generated.

**Input:**

* Java classes
* ... possibly more inputs like wsdl, which is currently not implemented.

**Output:**

* any text-based document or document fragments

**Features & Characteristics:**

* Contents could not only be generted into newly created files, but also into existing files, i.e., methods into existing java classes. Merging of contents into existing files will be done using structural merge mechanisms.
 * Structural merge mechanisms are currently implemented for Java, XML (rudimentärily), Java Property Syntax
 * Conflicts can be resolved individually but automatically by former configuration for each template
* CobiGen provides an Eclipse integration
* CobiGen comes with an extensive documentation for users and developers
* Projects using CobiGen will benefit from all maintenance updates 

###Current and past CobiGen applications (a selection)

* Generation of a Java CRUD application according to the Register Factory architecture. Hibernate entities were the input for the generation.
* Generation of an additional Java type hierarchy on top of existing Java classes in combination with additional methods to be integrated in the modified classes. Input and output were also here the Hibernate entites. 
* Generation of hash- and equals-methods as well as copy constructors dependending on the field types of the input Java class. Furthermore CobiGen is able to re-generate these methods/constructors triggered by the user, i.e, when fields have been changed.
* Generation of builder classes for generating testdata for JUnit-Tests. Input are the Hibernate entities.
* Extraction of JavaDoc of test classes and their methods for generating an csv document. Afterwards this document can be opened in Excel for further test documentation and maintenance.
