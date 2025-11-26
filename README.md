# Contributor License Agreement (CLA) Registry

Tento repozitár slúži ako jednoduchý **register schválených prispievateľov**, ktorí môžu prispievať do našich projektov.
Príspevky sú povolené iba používateľom, ktorí tu majú uložený svoj **hash GitHub používateľského mena**.

Repozitár neobsahuje žiadne osobné údaje – iba anonymné, nevratné **SHA-256 hashe**.

---

## 📝 Ako sa stať schváleným prispievateľom

1. Vygeneruj SHA-256 hash svojho GitHub username (návod nižšie).
2. Vytvor **pull request** do tohto repozitára.
3. Pridaj svoj hash do `contributors.json` alebo `contributors.txt`.
4. Po schválení PR môžeš prispievať do našich projektov.

---

## 🔐 Ako vygenerovať hash (SHA-256)

### 🔹 Windows (PowerShell – funguje na každom Windows 10/11)

```powershell
[Convert]::ToHexString([System.Security.Cryptography.SHA256]::HashData([Text.Encoding]::UTF8.GetBytes("GitHubUsername"))).ToLower()
```

### 🔹 Windows (krátka verzia, ak máš OpenSSL)

```powershell
echo -n "GitHubUsername" | openssl sha256
```

---

### 🔹 Linux / macOS (terminál)

```sh
echo -n "GitHubUsername" | sha256sum
```

Výstup bude vyzerať napr.:

```
f4c3b5678c9a...  -
```

Použi iba hex hash (časť pred medzerou).

---

## 📁 Štruktúra súborov

### `contributors.json`

```json
{
  "contributors": [
    "f4c3b5678c9a1e23d4...",
    "7bc9123ea4f9d8..."
  ]
}
```

### `contributors.txt`

```
f4c3b5678c9a1e23d4...
7bc9123ea4f9d8...
```

---

## 🤖 Ako systém overuje CLA

Naše nástroje alebo GitHub Actions:

1. získajú GitHub username committera,
2. vytvoria SHA-256 hash,
3. porovnajú ho so zoznamom hashov v tomto repozitári,
4. ak sa zhoduje → **CLA je platné**.

---

## 🛡️ Ochrana súkromia

* neukladáme mená,
* neukladáme e-maily,
* neukladáme adresy GitHub účtov,
* iba anonymné hashe.
