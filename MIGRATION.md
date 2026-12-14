# Migration guides

## From 1.x to 2.0

`@codama/renderers-demo` 2.0 renders IDLs of the [Codama spec v2](https://github.com/codama-idl/spec/blob/main/MIGRATION.md#from-1x-to-20). The generated documentation keeps the same structure as in 1.x, so the upgrade should be painless.

### Quick migration

Most projects get through the upgrade in three steps. The sections after this one go through every change in detail, should you need them.

**1. Install the new versions.** While 2.0 is in development, its releases publish under the `rc` dist-tag, and `latest` still points at 1.x. Ask for the release candidates explicitly, together with the Codama v2 CLI. Node.js 22.12.0 or later is now required, so Node.js 20 is no longer supported.

```sh
pnpm add -D @codama/renderers-demo@rc codama@rc @codama/upgrade@rc
```

**2. Upgrade your IDL.** The renderer only accepts IDLs of the v2 standard and rejects others with a `CODAMA_ERROR__VERSION_MISMATCH` error, so upgrade yours once and commit the result. Anchor IDLs don't need this step, as `@codama/nodes-from-anchor` converts them to v2 directly.

```sh
pnpm codama upgrade program/idl.json
```

If you'd rather keep your IDL as it is, upgrade it on the fly instead, by adding [`@codama/upgrade`](https://github.com/codama-idl/codama/tree/main/packages/upgrade) as a `before` visitor of your Codama configuration:

```json
{
    "idl": "program/idl.json",
    "before": ["@codama/upgrade"],
    "scripts": {
        "demo": { "from": "@codama/renderers-demo", "args": ["docs"] }
    }
}
```

**3. Regenerate your documentation.** Run `pnpm codama run --all` and have a look at the diff. The changes you're likely to see are listed below.

### Generated documentation

- **Names come from identifiers of any casing.** Identifiers keep their original casing in v2, e.g. `transfer_tokens` from an Anchor IDL. File names, links, struct field values and PDA seeds use their camelCase form, and titles use their title case form.
- **"See also" links to defined types are fixed.** They used to point to a `types` folder instead of the `definedTypes` folder the pages are written to.

    ```diff
    - - [AccountState](../types/accountState.md)
    + - [AccountState](../definedTypes/accountState.md)
    ```

- **Instruction arguments are the instruction data.** The "Instruction arguments" section renders the `data` of the instruction, which may be a struct or a link to a defined type. Enum variants render their `data` inline when it is a struct and under a `fields` field otherwise, and enum values render their payload, e.g. `Command.Move({ x: 1, y: 2 })`.
- **Unrenderable nodes throw.** Value nodes that can't be rendered in documentation, such as `injectedValueNode`, now throw a `CODAMA_ERROR__RENDERERS__UNSUPPORTED_NODE` error with the path of the node, instead of silently rendering an empty string.
