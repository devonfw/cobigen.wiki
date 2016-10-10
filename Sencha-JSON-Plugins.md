:toc:
toc::[]

= Sencha/JSON Plugins

== Overview

For the Sencha client generation, the user can choose between two possibilities:

* Direct Ext JS client generation
* Sencha Architect project with the related code generated

For the direct Ext JS client, Cobigen uses the Sencha plugin to perform the
merge of existent files, because it writes and manage JavaScript Sencha code
directly.
However, for the Sencha Architect project generation, Cobigen uses the JSONSencha
plugin, because Sencha Architect read the metadata files written in JSON to
import the project into the workspace.

Even being JavaScript and JSON very similar, for the mergers implementation,
must be used especific libraries. These are *RhinoJS 1.7R4* for Sencha merger and
*gson 2.7* for JSON merger.


[NOTE]
============================
* Sencha Ext JS Site: https://www.sencha.com/products/extjs/#overview
* GSON Documentation: https://github.com/google/gson/blob/master/UserGuide.md
* Rhino R74 Documentation: https://developer.mozilla.org/en-US/docs/Mozilla/Projects/Rhino/Documentation
============================

== Sencha Plugin

=== Introduction

Ext JS is a JavaScript library for the intercative web applications development
using tecnologies like AJAX, DOM and DHTML developed by Sencha.

As it is a JS library, for the merger implementation the Abstract Syntax Tree(AST)
must be managed adding, removing or updating nodes to fit the needs.
The AST is a representation of the JS code in a syntax tree, so the first step would be to
parse the JS code to obtain his AST. For all that purposes the plugin uses *Rhino 1.7R4*

So, taking this Ext JS code as example:

[source, javascript]
Ext.define('Sample.model.table.Table', {
    extend: 'Ext.data.Model',
    fields: [{
            name: 'id',
            type: 'int'
        }, {
            name: 'modificationCounter',
            type: 'int'
        }, {
            name: 'revision',
            type: 'int'
        }, {
            name: 'waiterId',
            type: 'int',
            allowNull: true
        }, {
            name: 'number',
            type: 'int'
        }, {
            name: 'state',
            type: 'auto'
        }
    ]
});

The resultant AST after the parsing would be:
image:images/howtos/sencha-jsone-plugin/01_ast.png[AST,width="450",link="images/howtos/sencha-json-plugin/01_ast.png"]

[NOTE]
=======
Is important to notice that the plugin is specific for EXT JS code
=======

=== Merge Process

==== 1. Getting the AST's

First of all, a node visitor must be extended from the `NodeVisitor` interface from Rhino.
The node visitor must override the method called visit that defines which nodes and
with which conditions that the node must have to be extacted.

The `JSNodeVisitor` is located at *merge.libextension* package.

[source, java]
public class JSNodeVisitor implements NodeVisitor {
    private List<ObjectProperty> propertyNodes;
    private List<PropertyGet> functionCall;
    private StringLiteral firstArgument;
    private ObjectLiteral root;
    @Override
    public boolean visit(AstNode node) {
        if (node instanceof ObjectProperty && node.depth() == 4) {
            ObjectProperty obj = (ObjectProperty) node;
            propertyNodes.add(obj);
        } else if (node.getType() == Token.GETPROP) {
            functionCall.add((PropertyGet) node);
        } else if (node instanceof StringLiteral && node.depth() == 3) {
            firstArgument = new StringLiteral();
            firstArgument = (StringLiteral) node;
        } else if (node.depth() == 3) {
            root = (ObjectLiteral) node;
        }
        return true;
    }
    ...
    ..
    .
  }

As the plugin is specific for EXT JS, the nodes required for the merge are:

* *FunctionCall* -> to get the Ext function
* *FirstArgument* -> to get the first argument of the Ext function
* *ObjectProperty* -> to get all the properties of the second argument of the Ext function (only needed for the tests purposes)
* *ObjectLiteral* -> to get the second argument of the Ext function, the ObjectLiteral will contain all the object properties

If in the future, the needs of development need more nodes types to be extracted,
the method visit must be updated.

Having set the `NodeVisitor`, the node extraction will be performed during the parsing of the input code:

[source, java]
private JSNodeVisitor parseAst(AstRoot ast, String reader, String file, CompilerEnvirons env)
       throws EvaluatorException {
       ast = new Parser(env).parse(reader, file, 1);
       JSNodeVisitor nodes = new JSNodeVisitor();
       ast.visitAll(nodes);
       return nodes;
}

If there are any syntax error, the `*EvaluatorException*` will be raised.
The returned JSNodeVisitor will have all the nodes extracted, because the method `visitAll()`
from the *AStRoot* class calls the previously implemented `visit()` method.

Calling the parser for the base and the patch strings will result on the respective AST's and NodeVisitors:

[source,java]
JSNodeVisitor nodesBase = new JSNodeVisitor();
JSNodeVisitor nodesPatch = new JSNodeVisitor();
try { // parsing the base
    nodesBase = parseAst(nodeBase, baseString, file, env);
} catch (EvaluatorException e) {
    throw new MergeException(base,
        "Syntax error at [" + e.lineNumber() + ", " + e.columnNumber() + "]");
}
try {// parsing the patch
    nodesPatch = parseAst(nodePatch, patch, patch, env);
} catch (EvaluatorException e) {
    throw new MergeException(base,
        "Patch syntax error at [" + e.lineNumber() + ", " + e.columnNumber() + "]");
}

=== 2. Merging the AST's

Actually, the merger only merge the second attribute of the Ext function. So, the merging will
be performed on the ObjectLiteral stored on the respective base and patch node visitors

[source,java]
JSMerge(nodesBase.getSecondArgument(), nodesPatch.getSecondArgument(), patchOverrides);

The method will go through the nodes contained into the ObjectLiteral calling himself in case 
that the node is another ObjectLiteral. The merge will add the inexistent object properties at the base
and habdling the conflicts at the StringLiteral, ArrayLiteral and ObjectProperty nodes dependening the value
of the `patchOverride`:

[source,java]
private void JSMerge(ObjectLiteral nodesBase, ObjectLiteral nodesPatch, boolean patchOverrides) {
        Map<String, AstNode> entryPatch = new HashMap<>();
        Map<String, AstNode> entryBase = new HashMap<>();
        for (ObjectProperty node : nodesPatch.getElements()) {
            entryPatch.put(node.getLeft().toSource(), node.getRight());
        }
        for (ObjectProperty node : nodesBase.getElements()) {
            entryBase.put(node.getLeft().toSource(), node.getRight());
        }
        for (Map.Entry<String, AstNode> obj : entryPatch.entrySet()) {
            String patchKey = obj.getKey();
            AstNode patchValue = obj.getValue();
            if (entryBase.containsKey(patchKey)) { // conflict
                if (entryPatch.get(patchKey) instanceof ObjectLiteral
                    && entryBase.get(patchKey) instanceof ObjectLiteral) { // If is another ObjectLiteral --> Recursion
                    JSMerge((ObjectLiteral) entryBase.get(patchKey), (ObjectLiteral) entryPatch.get(patchKey),
                        patchOverrides);
                } else if (entryPatch.get(patchKey) instanceof ArrayLiteral
                    && entryBase.get(patchKey) instanceof ArrayLiteral) {
                    if (patchOverrides) { // IF patchOverrides, just replace Value
                        handleConflictOverride(nodesBase, patchValue, patchKey);
                    } else { // If not patchOverride, add non existent properties
                        ArrayLiteral arrayPatch = (ArrayLiteral) entryPatch.get(patchKey);
                        ArrayLiteral arrayBase = (ArrayLiteral) entryBase.get(patchKey);
                        for (AstNode node : arrayPatch.getElements()) {
                            boolean exists = false;
                            for (AstNode contains : arrayBase.getElements()) {
                                if (contains.toSource().equals(node.toSource())) {
                                    exists = true;
                                    break;
                                }
                            }
                            if (!exists) {
                                arrayBase.getElements().add(node);
                            }
                        }
                    }
                } else if (entryPatch.get(patchKey) instanceof StringLiteral
                    && entryBase.get(patchKey) instanceof StringLiteral) {
                    if (patchOverrides) {
                        handleConflictOverride(nodesBase, patchValue, patchKey);
                    }
                } else { // IF not ObjectLiteral, not StringLiteral neither ArrayLiteral, and patchOverrides = true, merge
                    if (patchOverrides) {
                        handleConflictOverride(nodesBase, patchValue, patchKey);
                    }
                }
            } else { // If no conflict, add the property
                ObjectProperty toAdd = new ObjectProperty();
                toAdd.setLeftAndRight((AstNode) Node.newString(patchKey), patchValue);
                nodesBase.getElements().add(toAdd);
            }
        }
    }

