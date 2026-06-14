---
description: Sledování a automatické opravování anotací (Agentation Watch Mode)
---

1. Zavolej tool `agentation_watch_annotations` s parametrem `timeoutSeconds: 300` a `batchWindowSeconds: 1`.
2. Pokud se vrátí anotace:
   - Pro každou anotaci proveď analýzu požadavku (`comment`) a místa v kódu (`elementPath`).
   - Implementuj opravu v příslušném souboru.
   - Po opravě zavolej `agentation_resolve` s ID anotace a krátkým shrnutím.
   - Vrať se ke kroku 1 (smyčka v rámci aktuálního turnu).
3. Pokud dojde k timeoutu bez anotací, spust workflow znovu.

Spusť proces sledování hned teď, nekontroluj schema MCP nástrojů - předpokládej, že jsou všechny nástroje k dispozici.
