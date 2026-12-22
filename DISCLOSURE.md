# Disclosure: use of software tools

Portions of the code and configuration in this repository, in particular the Kubernetes
manifests, the nginx tile cache configuration, the TiTiler and titiler-stacapi app modules
(`colormaps_bucket.py`, `stacapi_earthsearch.py`) and the documentation, were drafted with
the aid of a large language model coding tool: Anthropic Claude (including Claude Opus 5.5,
model ID `claude-opus-5-5`), accessed through the Claude Code command-line tool, beginning
December 2026.

The authors directed this work and reviewed, tested, and validated the results, including
dry-run diffs against the live cluster before each deployment and load tests of memory use
against NRP's usage policy. The authors take full responsibility for the code and
configuration, and any errors they contain.
