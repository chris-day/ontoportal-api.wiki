# Endpoint Guide: Ontologies

## Purpose
Describe how to list and retrieve ontology metadata, submissions, and related resources.

## What the endpoint does
`/ontologies` is the canonical collection of ontology resources. Each ontology has links to submissions and classes.

## Example request
```bash
curl "https://data.bioontology.org/ontologies?apikey=YOUR_KEY"
```

## Example response (simplified)
```json
{
  "acronym": "NCIT",
  "name": "NCI Thesaurus",
  "@id": "https://data.bioontology.org/ontologies/NCIT",
  "@type": "http://data.bioontology.org/metadata/Ontology",
  "links": {
    "submissions": "https://data.bioontology.org/ontologies/NCIT/submissions",
    "classes": "https://data.bioontology.org/ontologies/NCIT/classes"
  }
}
```

## Field explanations
- `acronym`: short identifier used in URLs.
- `@id`: canonical ontology resource URL.
- `links`: navigation to related resources.

## Common pitfalls
- Missing API key.
- Ignoring `links` and hard-coding URLs.
