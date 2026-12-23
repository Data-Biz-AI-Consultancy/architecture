# Diagrams

| File | Purpose |
|---|---|
| [repo-alignment.mmd](repo-alignment.mmd) | Private nodes at the center, product repos as satellites |
| [target-architecture.mmd](target-architecture.mmd) | Editable Mermaid source of the target architecture |
| [target-architecture.svg](target-architecture.svg) | Vector overview used in the README |
| [target-architecture.png](target-architecture.png) | Raster export of the same overview |
| [taxonomy.mmd](taxonomy.mmd) | Editable Mermaid source of the asset taxonomy |
| [taxonomy.svg](taxonomy.svg) | Vector taxonomy: classes and members, not runtime arrows |
| [taxonomy.png](taxonomy.png) | Raster export of the taxonomy |
| [ontology.mmd](ontology.mmd) | Editable Mermaid source of the concept model |
| [ontology.svg](ontology.svg) | Vector ontology: concepts and relationships |
| [ontology.png](ontology.png) | Raster export of the ontology |

GitHub also renders the Mermaid diagrams in [docs/target-architecture.md](../docs/target-architecture.md) and [docs/taxonomy-and-ontology.md](../docs/taxonomy-and-ontology.md).

Repo alignment puts the three private nodes at the center and product repos around them as satellites. Taxonomy groups assets. Ontology names the concepts and how they relate. The target architecture diagram shows the runtime flow among nodes, hosts, products, utils, and GHCR.
