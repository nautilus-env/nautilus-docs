# Core Commands

These commands work directly on schema files and do not require a live database unless the generated client or runtime workflow depends on one later.

## `nautilus generate`

Generate client code from a schema file, an imported root file, or a schema
directory.

```text
Usage: nautilus generate [OPTIONS]
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Path to a schema file or directory |
| `--install` | Require the target-specific install step |
| `--no-install` | Skip the target-specific install step |
| `-v, --verbose` | Verbose output |
| `--standalone` | Rust only. Generate a crate that is the root of its own Cargo workspace |

Notes:

- the generator target is chosen from the schema’s `generator` block
- relative `output` paths resolve from the file that declares the generator. Generation replaces the entire output directory and refuses to replace a nonempty directory without a `.nautilus-generated` marker. See the [upgrade guide](/guide/upgrade-to-2#upgrade-the-cli-and-regenerate-clients) for existing generated clients.
- Rust output always includes `Cargo.toml` and `src/`. By default generation adds the crate to the containing Cargo workspace if one exists. Use `--no-install` to skip editing the workspace manifest. See [Rust generation](/clients/#rust).
- a root file follows `import` declarations; a directory assembles every `.nautilus` file directly inside it

## `nautilus validate`

Validate a schema file or directory without generating code.

```text
Usage: nautilus validate [OPTIONS]
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Path to a schema file or directory |

Use this command first when:

- checking a new schema
- debugging relation or type errors
- validating after manual edits

## `nautilus format`

Format one `.nautilus` schema file, or every schema file in a directory, in
place.

```text
Usage: nautilus format [OPTIONS]
```

Options:

| Option | Meaning |
| --- | --- |
| `--schema <SCHEMA>` | Path to a schema file or directory |

Formatting rewrites files in place. Pass a file to format just that file, or
pass a directory to format its schema files individually. Without `--schema`,
the formatter follows the auto-detected root and formats its imported files as well.

## Recommended Sequence

For schema authoring, the usual loop is:

```bash
nautilus validate --schema schema.nautilus
nautilus format --schema schema.nautilus
nautilus generate --schema schema.nautilus
```

For an imported schema root, use the root file consistently:

```bash
nautilus validate --schema ./schema/main.nautilus
nautilus format --schema ./schema/main.nautilus
nautilus generate --schema ./schema/main.nautilus
```

To assemble every `.nautilus` file directly inside one directory, pass the
directory instead:

```bash
nautilus validate --schema ./schema
nautilus format --schema ./schema
nautilus generate --schema ./schema
```
