The GO graphstore includes LEGO annotation models from Noctua as well as traditional GO annotations translated into the LEGO model. The graphstore is a [Blazegraph](https://www.blazegraph.com) RDF triplestore. The graphstore includes multiple named RDF graphs:
* `http://geneontology.org/rdf/` includes the asserted data
* `http://geneontology.org/rdf/inferred/` includes statements inferred using [RDFox](http://www.cs.ox.ac.uk/isg/tools/RDFox/) reasoning

Queries can be executed using the [SPARQL](https://www.w3.org/TR/sparql11-query/) query language via the [Blazegraph workbench](http://rdf.geneontology.org/blazegraph/). The SPARQL endpoint for programmatic access is `http://rdf.geneontology.org/blazegraph/sparql`.

A nice SPARQL tool which can also query the GO graphstore is [YASGUI](http://yasgui.org/short/S1HmCBFlg).

## Example SPARQL queries ##

### All genes annotated to 'nucleus' (including inferred) ###
```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX enabled_by: <http://purl.obolibrary.org/obo/RO_0002333>
PREFIX occurs_in: <http://purl.obolibrary.org/obo/BFO_0000066>
PREFIX involved_in: <http://purl.obolibrary.org/obo/RO_0002331>
PREFIX enables: <http://purl.obolibrary.org/obo/RO_0002327>
PREFIX part_of: <http://purl.obolibrary.org/obo/BFO_0000050>
PREFIX nucleus: <http://purl.obolibrary.org/obo/GO_0005634>

SELECT DISTINCT ?pr_type
FROM <http://geneontology.org/rdf/>
FROM <http://geneontology.org/rdf/inferred/>
WHERE
{
GRAPH <http://geneontology.org/rdf/> { ?pr rdf:type ?pr_type . }
FILTER(?pr_type != owl:NamedIndividual)
?pr enables:/occurs_in:/rdf:type nucleus: .
}
LIMIT 1000
```

### All genes annotated to 'signal transducer activity' but not 'signal transduction' ###

```sparql
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX enabled_by: <http://purl.obolibrary.org/obo/RO_0002333>
PREFIX occurs_in: <http://purl.obolibrary.org/obo/BFO_0000066>
PREFIX involved_in: <http://purl.obolibrary.org/obo/RO_0002331>
PREFIX enables: <http://purl.obolibrary.org/obo/RO_0002327>
PREFIX part_of: <http://purl.obolibrary.org/obo/BFO_0000050>
PREFIX signal_transducer_activity: <http://purl.obolibrary.org/obo/GO_0004871>
PREFIX signal_transduction: <http://purl.obolibrary.org/obo/GO_0007165>

SELECT DISTINCT ?pr_type
FROM <http://geneontology.org/rdf/>
FROM <http://geneontology.org/rdf/inferred/>
WHERE
{
GRAPH <http://geneontology.org/rdf/> { ?pr rdf:type ?pr_type . }
FILTER(?pr_type != owl:NamedIndividual)
?pr enables:/rdf:type signal_transducer_activity: .
FILTER NOT EXISTS { ?pr involved_in:/rdf:type signal_transduction: . }
}
```

### GPAD from LEGO ###

The output is not quite valid GPAD format, but this query is meant to extract GPAD annotation content from inferred relations within LEGO models. The line `VALUES ?pr { <http://model.geneontology.org/57f1b14b00000123/57f1b14b00000125> }` specifies a gene product individual from a Noctua model for which to output annotations. This could be replaced by a `VALUES` block specifying the gene product type.

```sparql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX enabled_by: <http://purl.obolibrary.org/obo/RO_0002333>
PREFIX occurs_in: <http://purl.obolibrary.org/obo/BFO_0000066>
PREFIX involved_in: <http://purl.obolibrary.org/obo/RO_0002331>
PREFIX enables: <http://purl.obolibrary.org/obo/RO_0002327>
PREFIX part_of: <http://purl.obolibrary.org/obo/BFO_0000050>
PREFIX evidence: <http://geneontology.org/lego/evidence>
PREFIX gomodel: <http://model.geneontology.org/>
PREFIX acts_upstream_of: <http://purl.obolibrary.org/obo/RO_0002263>
PREFIX acts_upstream_of_or_within: <http://purl.obolibrary.org/obo/RO_0002264>
PREFIX involved_in_regulation_of: <http://purl.obolibrary.org/obo/RO_0002428>
PREFIX involved_in_negative_regulation_of: <http://purl.obolibrary.org/obo/RO_0002430>
PREFIX involved_in_positive_regulation_of: <http://purl.obolibrary.org/obo/RO_0002429>
PREFIX involved_in_or_involved_in_regulation_of: <http://purl.obolibrary.org/obo/RO_0002431>

SELECT DISTINCT ?pr_type ?rel_label ?target_type ?target_type_label (GROUP_CONCAT(DISTINCT ?extension_str ; separator=",") AS ?extensions) ?evidence_type ?with ?contributor ?date ?source
FROM <http://geneontology.org/rdf/>
FROM <http://geneontology.org/rdf/inferred/>
WHERE {
# Specify the model from which to output annotations (a query against all models is too big)
?pr rdfs:isDefinedBy <http://model.geneontology.org/584b49fa00000005> .
# Blazegraph-specific hint to query optimizer
hint:Prior hint:runFirst true .
# Annotation relations between gene product and GO term instance (?target)
VALUES ?rel { 
    enables:
    involved_in: 
    part_of: 
    acts_upstream_of: 
    acts_upstream_of_or_within: 
    involved_in_regulation_of: 
    involved_in_negative_regulation_of: 
    involved_in_positive_regulation_of: 
    involved_in_or_involved_in_regulation_of: }
# The main annotation relation
?pr ?rel ?target .
# Exclude redundant links between gene product and target
FILTER NOT EXISTS {
    ?pr ?other_rel ?target .
    ?other_rel rdfs:subPropertyOf+ ?rel . 
}
# Label for annotation relation
?rel rdfs:label ?rel_label .
# Only get asserted types for the annotation target (for now, until we can exclude redundant types with reasonable performance)
GRAPH <http://geneontology.org/rdf/> { ?target rdf:type ?target_type . }
# Label for annotation target class
?target_type rdfs:label ?target_type_label .
# Only get asserted types for the gene product (these will be e.g. gene IDs)
GRAPH <http://geneontology.org/rdf/> { ?pr rdf:type ?pr_type . }
# Label for the gene product type
?pr_type rdfs:label ?pr_label .
# Annotation extensions
OPTIONAL {
    # Link between annotation target and connected individual
    ?target ?extension_rel ?extension . 
    # We don't want a link back to the gene product being annotated
    FILTER(?extension != ?pr)
    # Exclude redundant links between target and extension
    FILTER NOT EXISTS {
        ?target ?other_extension_rel ?extension .
        ?other_extension_rel rdfs:subPropertyOf+ ?extension_rel . 
    }
    # Label for the extension relationship
    ?extension_rel rdfs:label ?extension_rel_label .
    # Only get asserted types for the extension filler (for now, until we can exclude redundant types with reasonable performance)
    GRAPH <http://geneontology.org/rdf/> { ?extension rdf:type ?extension_type . }
    # Label for the extension filler type
    ?extension_type rdfs:label ?extension_type_label .
    # Turn into string which can be grouped with other extensions to one annotation
    BIND (CONCAT(STR(?extension_rel_label), "(", STR(?extension_type_label), ")") AS ?extension_str)
}
# Only find GO terms as targets
FILTER(STRSTARTS(STR(?target_type), "http://purl.obolibrary.org/obo/GO_")) # would be better to do this via isDefinedBy
# Evidence annotations
OPTIONAL {
    # Evidence is attached as an axiom annotation
    ?axiom rdf:type owl:Axiom .
    # Because the connection between the gene product and the target is typically inferred, 
    # we are simply taking evidence attached to any edge directly connected to the target instance. 
    { ?axiom owl:annotatedTarget ?target } UNION { ?axiom owl:annotatedSource ?target . }
    # Link between axiom and evidence
    ?axiom evidence: ?evidence .
    # Only get asserted types for the evidence
    GRAPH <http://geneontology.org/rdf/> { ?evidence rdf:type ?evidence_type . }
    # Exclude OWL cruft
    FILTER(?evidence_type != owl:NamedIndividual)
    # Additional values associtated with the evidence
    ?evidence dc:contributor ?contributor .
    ?evidence dc:date ?date .
    ?evidence dc:source ?source .
    OPTIONAL { ?evidence <http://geneontology.org/lego/evidence-with> ?with }
}
}
# Be sure to have the ?pr instance in the GROUP BY, or else independent annotations will be incorrectly merged
GROUP BY ?pr ?pr_type ?pr_label ?rel_label ?target ?target_type ?target_type_label ?evidence ?evidence_type ?with ?contributor ?date ?source
LIMIT 1000
```

### Number of contributions per annotator, by counting evidence instances ###

```sparql
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX owl: <http://www.w3.org/2002/07/owl#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX evidence: <http://geneontology.org/lego/evidence>

SELECT ?contributor (COUNT(DISTINCT ?evidence) AS ?contributions)
FROM <http://geneontology.org/rdf/>
WHERE
{
?axiom evidence: ?evidence .
?evidence dc:contributor ?contributor .
}
GROUP BY ?contributor
ORDER BY DESC(?contributions)
```