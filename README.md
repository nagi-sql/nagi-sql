<div align="center">

<img src="https://raw.githubusercontent.com/nagi-sql/nagi/refs/heads/main/images/logo.svg" alt="Logo" width="200">

# nagi-sql

[![pypi](https://img.shields.io/pypi/v/nagi-sql.svg?labelColor=374151&color=60a5fa)](https://pypi.python.org/pypi/nagi-sql)
[![npm](https://img.shields.io/npm/v/nagi-sql.svg?labelColor=374151&color=60a5fa)](https://www.npmjs.com/package/nagi-sql)
[![VS Code Marketplace](https://vsmarketplacebadges.dev/version/nagi-sql.nagi-sql.svg?label=VS%20Code%20Marketplace&logo=visual-studio-code&labelColor=374151&color=60a5fa)](https://marketplace.visualstudio.com/items?itemName=nagi-sql.nagi-sql)
[![Open VSX Registry](https://img.shields.io/open-vsx/v/nagi-sql/nagi-sql?label=Open%20VSX%20Registry&labelColor=374151&color=60a5fa)](https://open-vsx.org/extension/nagi-sql/nagi-sql)

Formatter / Linter / Type Checker / Language Server for SQL

[Documentation](https://nagi-sql.dev)

## Getting started

Configure `nagi.toml` in your repository, then run `nagi` CLI or open in your Editor.

<table>
<tr>
<td>

```toml
[sources.app]
dialect = "PostgreSQL"
include = ["sql/queries/**/*.sql"]
connection = { database = "app" }
migration = {
  include = ["sql/migrations/**/*.sql"],
}
```

</td>
</tr>
</table>

## Free and Crew

Free to try with limits on type checking. [Crew plan](https://nagi-sql.dev/pricing) removes them.

## License

[nagi SQL Commercial License](https://raw.githubusercontent.com/nagi-sql/nagi-sql/refs/heads/main/LICENSE)

</div>

