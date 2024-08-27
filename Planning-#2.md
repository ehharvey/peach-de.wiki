# Stack brainstorming
* WM base code from: https://github.com/mcpcpc/xwm
  * Rewrite to C++
  * Add credential passing / interop with core (graphql?)
  * Rust GraphQL server: https://github.com/graphql-rust/juniper
* Core
  * Elixir or something else?
  * GraphQL server


# Workflow
There exists workflow systems, like Temporal, that aims to provide a reliable state-machine system that abstracts transient errors out. It's a little similar to Oban. Oban likely works for our needs here. Temporal's main draw for this project is its polyglot support, however that should be doable anyhow with WASM anyways.

# Search
Apache Lucene looks like a promising library for file indexing. It's Java-based, meaning I need to figure out interop.
Lucene and the WM brings up a question as to how the components should interop. My preference is Core being the single API for all components. A possibility is to have other components (Lucene and WM) host their own graphql endpoints that Core forwards to.