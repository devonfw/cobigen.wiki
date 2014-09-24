= XML Plug-in
The CobiGen XML Plug-in currently only provides different merge mechanisms for XML result documents.

== Merger extensions
There are two merge strategies for Java sources, which can be configured in the templates.xml:

* Merge strategy `javamerge` (merges two Java resources and keeps the existing Java elements on conflicts)
* Merge strategy `javamerge_override` (merges two Java resources and overrides the existing Java elements on conflicts)

TODO describe processing