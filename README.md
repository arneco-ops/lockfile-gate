# lockfile-gate

Zentrale Prüfung von package-lock.json gegen OSV (nur MAL-Einträge) und die Liste in bad-packages.txt.

Aufruf in einer Pipeline, Skript auf einen Commit gepinnt, Liste vom Hauptbranch:

```sh
node -e "fetch(process.argv[1]).then(r=>{if(!r.ok)throw new Error(r.status);return r.text()}).then(t=>require(\"fs\").writeFileSync(\"/tmp/gate.mjs\",t))" <URL zu gate.mjs> && node /tmp/gate.mjs . --bad-url <URL zu bad-packages.txt>
```

Exit-Codes: 0 keine Treffer, 1 Treffer, 2 keine Lockfiles, 3 OSV oder Liste nicht erreichbar und kein Treffer.
