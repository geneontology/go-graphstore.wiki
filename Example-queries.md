## Example SPARQL queries ##

### GPAD from LEGO ###

The output is not quite valid GPAD format, but this query is meant to extract GPAD annotation content from inferred relations within LEGO models. The line `VALUES ?pr { <http://model.geneontology.org/57f1b14b00000123/57f1b14b00000125> }` specifies a gene product individual from a Noctua model for which to output annotations. This could be replaced by a `VALUES` block specifying the protein type.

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

SELECT ?pr_type ?pr_label ?rel_label ?target_type ?target_type_label (GROUP_CONCAT(DISTINCT ?extension_str ; separator=",") AS ?extensions) ?evidence_type ?with ?contributor ?date ?source
FROM <http://geneontology.org/rdf/>
FROM <http://geneontology.org/rdf/inferred/>
WHERE {
VALUES ?pr { <http://model.geneontology.org/57f1b14b00000123/57f1b14b00000125> }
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
?pr ?rel ?target .
FILTER NOT EXISTS {
    ?pr ?other_rel ?target .
    ?other_rel rdfs:subPropertyOf+ ?rel . 
}
?rel rdfs:label ?rel_label .
GRAPH <http://geneontology.org/rdf/> { ?target rdf:type ?target_type . }
?target_type rdfs:label ?target_type_label .
GRAPH <http://geneontology.org/rdf/> { ?pr rdf:type ?pr_type . }
?pr_type rdfs:label ?pr_label .
OPTIONAL {
    ?target ?extension_rel ?extension . 
    FILTER(?extension != ?pr)
    FILTER NOT EXISTS {
        ?target ?other_extension_rel ?extension .
        ?other_extension_rel rdfs:subPropertyOf+ ?extension_rel . 
    }
    ?extension_rel rdfs:label ?extension_rel_label .
    GRAPH <http://geneontology.org/rdf/> { ?extension rdf:type ?extension_type . }
    ?extension_type rdfs:label ?extension_type_label .
    BIND (CONCAT(STR(?extension_rel_label), "(", STR(?extension_type_label), ")") AS ?extension_str)
}
FILTER(STRSTARTS(STR(?target_type), "http://purl.obolibrary.org/obo/GO_")) # would be better to do this via isDefinedBy
OPTIONAL {
    ?axiom rdf:type owl:Axiom .
    { ?axiom owl:annotatedTarget ?target } UNION { ?axiom owl:annotatedSource ?target . }
    ?axiom evidence: ?evidence .
    GRAPH <http://geneontology.org/rdf/> { ?evidence rdf:type ?evidence_type . }
    FILTER(?evidence_type != owl:NamedIndividual)
    ?evidence dc:contributor ?contributor .
    ?evidence dc:date ?date .
    ?evidence dc:source ?source .
    OPTIONAL { ?evidence <http://geneontology.org/lego/evidence-with> ?with }
}
}
GROUP BY ?pr ?pr_type ?pr_label ?rel_label ?target_type ?target_type_label ?evidence_type ?with ?contributor ?date ?source
LIMIT 1000
```