# My Test Ontologies

A test ontology and vocabulary repository configured to build and publish a Radical Transparency (RT) semantic artefact catalog using [`cedricdcc/RT-catalog-of-ontologies-and-vocabularies-action`](https://github.com/cedricdcc/RT-catalog-of-ontologies-and-vocabularies-action).

## Repository Layout

```text
.
├── .github/workflows/publish-catalog.yml   # CI/CD workflow running the RT Catalog Action
├── .rt-manifest.yaml                       # Catalog & resource metadata manifest
├── test-ontology/
│   ├── test-ontology.ttl                   # Primary OWL 2 Turtle ontology
│   └── index.html                          # Human-readable HTML documentation
├── sensor-ontology/
│   ├── sensor-ontology.ttl                 # Primary OWL 2 Turtle ontology
│   └── index.html                          # Human-readable HTML documentation
├── unit-vocab/
│   ├── unit-vocab.rdf                      # SKOS vocabulary in RDF/XML
│   └── index.html                          # Human-readable HTML documentation
└── README.md
```

## How the Workflow Works

On pushes to `main` (and `workflow_dispatch`), [`.github/workflows/publish-catalog.yml`](.github/workflows/publish-catalog.yml) runs `cedricdcc/RT-catalog-of-ontologies-and-vocabularies-action@main` to:

1. **Validate & Transcode**: Validates every resource's RDF and HTML documentation, then auto-generates missing serializations (`ttl`, `jsonld`, `rdf`).
2. **Preserve Immutable Versions**: Loads prior published versions from the `gh-pages` branch (`previous_version_source: gh-pages`) and merges new versions under `<resource-id>/<version>/`.
3. **Generate RT Metadata**: Produces RFC 9264 linksets (`linkset.json` and `linkset`), a DCAT v3 catalog (`catalog.ttl`, `catalog.jsonld`, `catalog.rdf`, `catalog.html`, `index.html`), a ResourceSync `sitemap.xml`, RFC 9727 `/.well-known/api-catalog`, and `rt-state.json`.
4. **Publish & Configure `w3id.org`**:
   - Pushes the built catalog bundle to the `gh-pages` branch (`publish_gh_pages: "true"` on non-PR runs).
   - Generates and validates `cedricdcc-my-ontologies.conf` for `w3id.org` nginx routing. If `W3ID_APP_TOKEN` is configured, opens/updates a PR in `cedricdcc/w3id.org`; otherwise falls back cleanly to `artifact-only` mode and uploads the `rt-catalog-bundle` workflow artifact.

On `pull_request` events, `publish_gh_pages` is disabled and `w3id_update_mode` is set to `artifact-only` so PRs validate the build without mutating `gh-pages` or `w3id.org`.

## Setup Notes

1. **GitHub Pages**: After the first passing run pushes the `gh-pages` branch, enable **Settings → Pages → Deploy from a branch → `gh-pages` (`/ (root)`)** so the catalog is served at `https://cedricdcc.github.io/my-ontologies/`.
2. **Optional `w3id.org` PR Automation**: Add a repository secret named `W3ID_APP_TOKEN` (a GitHub App token or PAT with `contents:write` and `pull_requests:write` on `cedricdcc/w3id.org`) to enable automated PR creation.

## Publishing a New Version

1. Update `owl:versionInfo` and `owl:versionIRI` (or `dct:hasVersion`) in the resource's RDF file (and update `describedby` in `.rt-manifest.yaml` and the corresponding `index.html` to match).
2. Commit and push to `main` — previous versions on `gh-pages` are preserved automatically alongside the new version.
