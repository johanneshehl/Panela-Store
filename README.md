# Panela Store

Dieser Ordner ist der App-Store. Panela lädt daraus nur zwei kleine Dateien:

| Datei | Inhalt |
|---|---|
| `catalog.json` | alle Apps mit ihren Manifesten (wenige KB) |
| `catalog.json.sig` | Ed25519-Signatur des Katalogs |

Die App-Images liegen **nicht** hier, sondern in einer Container-Registry (z. B. `ghcr.io`).
Panela lädt sie erst beim Installieren und löscht sie beim Deinstallieren wieder.

Die Dateien werden von `tools/publish.js` geschrieben. Bitte nicht von Hand ändern,
sonst passt die Signatur nicht mehr und Panela verweigert die Installation.
