# Coding Standards

## Observed conventions

The current application contains one Java class under
`com.d20.guildops`. It uses four-space indentation, a PascalCase class name,
and a camelCase `main` method. PascalCase capitalizes each word in a class
name; camelCase starts with a lowercase word and capitalizes later words. The
repository's `.editorconfig` specifies
UTF-8, LF line endings, final newlines, trimmed trailing whitespace, and
four-space indentation for Java, XML, YAML, and properties files.

## Guidance

Follow the existing source style and Java conventions. Keep the app as one
service with clear feature areas. Keep game rules separate from web-request
and database details where practical. Do not create feature areas before
there is real behavior to put in them. Add or update tests for changed
behavior.

No formatter or static-analysis configuration was found. Follow
`.editorconfig`; do not introduce new tooling without an agreed need.
