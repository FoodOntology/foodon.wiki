We recognize that FoodOn itself is a very large ontology, especially if one works with some variants like foodon_siren.owl. For reuse it becomes important to just select the terms and axioms one needs for a smaller import file.

Lets say one has the task of creating an ontology import file to import selected FoodOn terms into one's ontology. The [Ontofox](http://ontofox.hegroup.org/) ontology import file service is a convenient tool to enter them into by hand directly, and retrieve the OWL file equivalent that includes annotation (label, description) and other axioms you are interested in.  The Ontofox specification file it generates can then be reused in the future to import updated versions of those terms.  Here is an example specification file:

    [URI of the OWL(RDF/XML) output file]
    http://purl.obolibrary.org/obo/[my ontology name]/imports/foodon_import.owl#

    [Source ontology]
    FOODON

    [Low level source term URIs]
    http://purl.obolibrary.org/obo/FOODON_03411408
    http://purl.obolibrary.org/obo/FOODON_03414464

    [Top level source term URIs and target direct superclass URIs]
    http://purl.obolibrary.org/obo/FOODON_03411564 # food source

    [Source term retrieval setting]
    includeAllIntermediates

    [Source annotation URIs]
    http://www.w3.org/2000/01/rdf-schema#label
    http://purl.obolibrary.org/obo/IAO_0000115 #iao:definition
    http://purl.obolibrary.org/obo/IAO_0000118 #iao:alternative term
    http://www.geneontology.org/formats/oboInOwl#hasSynonym

    [Source annotation URIs to be excluded]

**Import By Tree Root Term**

Say one wants to import a whole tree of terms from FoodOn.  A current limitation with Ontofox is that it won't package up all underlying terms for a given term id that you enter there, like FOODON_03411564 = "food source".  Similarly, although Stanford Protégé OWL ontology editor has a way of enabling one to select classes and make a new ontology out of selected classes, each item has to be selected manually in their interface, which is painful when there are thousands of items descended from a root item that one wants to import.

The "Texas Chainsaw Massacre" approach can work in a pinch: load up FoodOn in Protégé, delete all the items one doesn't want by using the [X] option at top of Class tab above hierarchy display.  Use the "(o) delete _______ and asserted descended classes" option. But this is not a convenient way to use FoodOn over time since this culling would have to be redone.

Instead, we suggest using a combination of Ontofox and the following SPARQL query in Protégé 5. (One may need to load the "SPARQL Query" plugin; the builtin protégé "SPARQL" tab doesn't work on my mac; finally, be patient when clicking on that tab since it can take a while to show a default query and cursor because it is running some check on the ontology first).

This query retrieves all underlying terms for the given top classes.  Add more top-level FoodOn ids and/or make them more specific if desired.

    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX obo: <http://purl.obolibrary.org/obo/>
    SELECT DISTINCT ?id ?parent ?label ?definition
    	WHERE {
    		{?parent rdfs:subClassOf* obo:FOODON_03411297} #animal food source
    		UNION {?parent rdfs:subClassOf* obo:FOODON_03411347} # plant food source
    		UNION {?parent rdfs:subClassOf* obo:FOODON_03470107} #preservation type    

    		?id rdfs:subClassOf ?parent.
    		OPTIONAL {?id rdfs:label ?label}.
    		OPTIONAL {?id obo:IAO_0000115 ?definition.}
    	}
    ORDER BY ?parent ?label ?uiLabel

Below is a more precise query that gets only the "leaf" term ids, and so skips label and definition etc.  We insert these results in the Ontofox form/specification file "[Low level source term URIs]" section, and we tell Ontofox to retrieve all parent terms with the "includeAllIntermediates" parameter.

    PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
    PREFIX obo: <http://purl.obolibrary.org/obo/>
    SELECT DISTINCT ?id
    	WHERE {
    		{?parent rdfs:subClassOf* obo:FOODON_03411297} #animal food source
    		UNION {?parent rdfs:subClassOf* obo:FOODON_03411347} # plant food source
    		UNION {?parent rdfs:subClassOf* obo:FOODON_03470107} #preservation type
    		?id rdfs:subClassOf ?parent.
    	}
    ORDER BY ?label

A trick with the Protégé SPARQL Query is that one can copy the results in the result pane by clicking the cursor there, and then CTRL-a CTRL-c directly.  This provides a list of ontology term ids with their full URL which can be pasted directly into the Ontofox specification file.

Let us know if this works well for you. There may be a few gremlins still in the number of terms one can retrieve from Ontofox, or the type of axiom included in the resulting import file.
