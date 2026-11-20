# Where Particle Search comes from

Particle Search is a maintained fork of
[Open Semantic Search](https://opensemanticsearch.org) by Markus Mandalka and
contributors. Upstream has had no code changes since October 2022 (the main
repository received one documentation fix in April 2025). This fork keeps the
software running on current systems and carries fixes forward.

Particle Search is not affiliated with or endorsed by the Open Semantic Search
project.

## License

Everything imported from upstream is licensed under the
[GNU General Public License v3.0](LICENSE), and so is this fork. Third-party
components keep their own licenses (see below).

## What was imported

The `upstream` branch holds upstream code with no edits of ours. It was built
on 2026-11-20 like this:

1. The main repository
   [opensemanticsearch/open-semantic-search](https://github.com/opensemanticsearch/open-semantic-search)
   at `cd141275` (2025-04-19), with its full history.
2. Each upstream sub-repository below was merged into `src/<name>` with its
   full history (a subtree merge), replacing the git submodule that pointed to
   it. All were taken at the tip of their `master` branch.

| Path | Upstream repository | Commit | Last upstream change |
|---|---|---|---|
| `src/solr-php-ui` | [opensemanticsearch/solr-php-ui](https://github.com/opensemanticsearch/solr-php-ui) | `4e9ce94f` | 2021-12-19 |
| `src/open-semantic-etl` | [opensemanticsearch/open-semantic-etl](https://github.com/opensemanticsearch/open-semantic-etl) | `f51efea6` | 2022-10-09 |
| `src/solr-ontology-tagger` | [opensemanticsearch/solr-ontology-tagger](https://github.com/opensemanticsearch/solr-ontology-tagger) | `1a06af97` | 2022-01-16 |
| `src/open-semantic-visual-graph-explorer` | [opensemanticsearch/open-semantic-visual-graph-explorer](https://github.com/opensemanticsearch/open-semantic-visual-graph-explorer) | `7fcd0635` | 2020-01-16 |
| `src/open-semantic-search-apps` | [opensemanticsearch/open-semantic-search-apps](https://github.com/opensemanticsearch/open-semantic-search-apps) | `a9817d16` | 2022-10-09 |
| `src/open-semantic-entity-search-api` | [opensemanticsearch/open-semantic-entity-search-api](https://github.com/opensemanticsearch/open-semantic-entity-search-api) | `e1e4feb5` | 2022-10-09 |
| `src/solr-relevance-ranking-analysis` | [opensemanticsearch/solr-relevance-ranking-analysis](https://github.com/opensemanticsearch/solr-relevance-ranking-analysis) | `b3fb3e72` | 2019-10-28 |
| `src/solr-synonames` | [opensemanticsearch/solr-synonames](https://github.com/opensemanticsearch/solr-synonames) | `8e1de525` | 2020-10-04 |
| `src/spacy-services.deb` | [opensemanticsearch/spacy-services.deb](https://github.com/opensemanticsearch/spacy-services.deb) | `d20e81a3` | 2021-12-25 |
| `src/spacy-services.deb/src/spacy-services` | [opensemanticsearch/spacy-services](https://github.com/opensemanticsearch/spacy-services) (MIT, a fork of explosion/spacy-services) | `bfaa4fab` | 2022-10-09 |

`src/spacy-services` was a submodule nested inside `spacy-services.deb`. It was
imported later (2026-11-21) to carry a fix, the same way as the others.

`src/open-semantic-entity-search-api` is 5 commits ahead of the commit the
upstream main repository pinned (`8fceefc5`). All other paths match the pins.

### Kept as submodules (third-party projects)

| Path | Project | Pinned commit |
|---|---|---|
| `src/tika-python` | [chrismattmann/tika-python](https://github.com/chrismattmann/tika-python) (Apache-2.0) | `c0d716e1` |
| `src/cytoscape.js` | [cytoscape/cytoscape.js](https://github.com/cytoscape/cytoscape.js) (MIT) | `6221bfcd` |
| `src/cytoscape.js-panzoom` | [cytoscape/cytoscape.js-panzoom](https://github.com/cytoscape/cytoscape.js-panzoom) (MIT) | `123c3d2e` |

### Left out

`src/solr.deb` and `src/tika-server.deb` were upstream submodules for Debian
packaging. Neither upstream repository has a license, so they cannot be
redistributed. Their job (installing Solr and the Tika server) will be done by
this fork's own install.

## Reading history

`git log` shows every upstream commit. For a single file, history before the
import lives at the file's path inside its original repository. Example:

```bash
# history of etl_web.py before it moved into src/open-semantic-etl
git log <import-commit>^2 -- src/opensemanticetl/etl_web.py
```

`<import-commit>` is the "Import open-semantic-etl with history" merge;
`^2` is its upstream parent.

## Plan

1. Bring in the fixes we run in production (they exist so far only as edited
   files on our server), one commit per fix, each with its reason.
2. A reproducible install from this repository, replacing the old `.deb`
   packages.
3. Modernize the stack: Solr 7.7 to a supported Solr, Neo4j 3.5, Python
   dependencies.
4. Fixes that also apply upstream are offered back as well.

## Where it is going

Steps 1 to 3 make the software solid. After that, Particle Search becomes the
place where everything we collect gets indexed and connected: news, research
feeds, RSS, files and web pages, each one a "particle". The ETL already does the
gathering, text extraction and entity tagging. The next layers are:

- **Aggregation:** many sources about the same event, person or topic linked
  into one picture, not a list of separate hits.
- **Enrichment with LLMs:** summaries, entities, relations and claims added to
  each particle, kept apart from the original text and marked as generated.
- **Projections:** looking ahead from what has been collected. Each projection
  is stored with its date, its basis and what would prove it wrong, then
  checked against what actually happened. Hits and misses are scored by code,
  not by the model that made the projection. That track record is what makes
  the projections worth trusting, or shows where they are not.

These come in that order, each on top of a search base that already works.
