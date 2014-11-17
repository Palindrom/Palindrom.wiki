Glossary of terms used in JSON Patch (RFC 6902):
- **operation**: verb specifying the change in JSON document, e.g. `"add"` | `"remove"` | `"replace"` | `"move"` | `"copy"` | `"test"`
- **operation object**: *operation* with a path and possibly a value, e.g. `{"op":"replace", "path":"/Current/Answers/0/Choose$", "value":1}`
- **sequence of operations**: array of *operation objects*, e.g. `[{"op":"replace", "path":"/Current/Answers/0/Choose$", "value":1}, ...]`
- **JSON-Patch document**: *sequence of operations* delivered as `Content-Type: application/json-patch+json` over HTTP protocol (or WebSockets)
- **batch of sequences**: queue or other group of *sequences of operations* (array of arrays of operation objects). This term is not part of RFC 6902, but coined for the purpose of PuppetJs