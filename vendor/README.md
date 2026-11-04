# vendor/

Fichiers tiers servis par le site lui-même, pour que Matcha Frame fonctionne sans serveur externe et hors connexion (via `sw.js`).

| Fichier | Origine | Version | Licence |
|---|---|---|---|
| `pyodide/pyodide.js`, `pyodide.asm.js`, `pyodide.asm.wasm`, `python_stdlib.zip`, `pyodide-lock.json` | paquet npm `pyodide` | 0.26.4 | MPL-2.0 |
| `pyodide/pyaaf2-1.7.1-py2.py3-none-any.whl` | PyPI `pyaaf2` | 1.7.1 | MIT |

Les empreintes SHA-256 sont dans `SHA256SUMS`. Ces fichiers sont publics : aucun contenu privé ici.

Mise à jour : remplacer les fichiers par une version testée de Pyodide et de pyaaf2, mettre à jour le nom du wheel dans le code de Matcha Frame et changer `CACHE` dans `sw.js` pour renouveler le cache des visiteurs.
