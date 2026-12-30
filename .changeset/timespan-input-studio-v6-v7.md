---
'@seidhr/sanity-plugin-timespan-input': major
---

Support Sanity Studio v6 and v7

- Peer dependencies are now `sanity ^6.27.0 || ^7.0.0`, `react ^19.2.2` and `styled-components ^6.1.15`. Studio v3 to v5 and React 18 are no longer supported; stay on 4.x for those.
- The package is ESM only. The CommonJS build is gone, and Node.js 22.12 or later is required.
- The input imports `MemberField` from the Studio's internals entry, since Studio v7 no longer exports it from `sanity`.
- The `Timespan` schema type is now registered in `IntrinsicDefinitions` under its own type name. With the old `timespan` key, Studio v6 and v7 lost the field types inside `defineType`, so callbacks such as `validation: (rule) => …` in a Studio's own schema failed type-checking.
