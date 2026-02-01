# Endpoint Guide: Classes (Concepts)

## Purpose
Explain how to access classes and traverse ontology hierarchies.

## What the endpoint does
Class endpoints support roots, parents, children, ancestors, and descendants.

## Example request
```bash
curl "https://data.bioontology.org/ontologies/NCIT/classes/roots?apikey=YOUR_KEY"
```

## Example response (simplified)
```json
{
  "@id": "https://data.bioontology.org/ontologies/NCIT/classes/http%3A%2F%2Fpurl.bioontology.org%2Fontology%2FNCIT%2FC000000",
  "prefLabel": "Neoplasm",
  "links": {
    "children": "https://data.bioontology.org/ontologies/NCIT/classes/.../children"
  }
}
```

## Field explanations
- `prefLabel`: preferred name.
- `synonym`, `definition`, `semanticType`: descriptive metadata when available.
- `links.children`, `links.parents`, `links.ancestors`: navigation targets.

## Common pitfalls
- Class IDs must be URL-encoded.
- Hierarchies can be DAGs, not simple trees.
