<!-- 
Detta är en AI-guide (AGENTS.md) genererad för projektet.
Den innehåller instruktioner för arkitektur, byggkommandon, tester och regler för AI-assistenter.
-->

## Agent Rules / AI Context
You MUST automatically update the context checkpoint file at `.agents/context_checkpoint.md` in the workspace at the end of each response, eller närhelst koden ändras, för att upprätthålla en källa till sanning för kodbasens kontext.

Checkpoint-filen `.agents/context_checkpoint.md` måste följa denna mall:

```markdown
### 🛠️ Tech Stack
* **Language & Runtime**: ...
* **Core Libraries & Frameworks**: ...
* **Packaging & Signing**: ...

---

### 🏛️ Architecture & Files
* **Component Name**: Description ([File](file:///path/to/File))

---

### 📋 Current Status & Tasks
* **Task Description**: Current state, details, etc.

---

### 🐛 Open / Historical Bugs
* **Bug**: Description and remediation.
```
Se till att redigera/uppdatera `.agents/context_checkpoint.md` med filredigeringsverktygen närhelst ändringar görs under sessionen. Vid projektstart, analysera kodbasen och fyll i Tech Stack och Arkitektur.

---

## Arkitektur
*(Fylls i automatiskt av AI eller utvecklaren vid projektstart)*
* **Översikt**: Beskrivning av applikationens arkitektur och kärnmoduler.

---

## Bygg- och utvecklingskommandon
*(Anpassas för projektets specifika verktyg)*
- **Start / Dev**: Kommando för att köra lokalt.
- **Bygg**: Kommando för att kompilera/paketera.
- **Test**: Kommando för att köra tester.

---

## Agent Tool & Sandbox Rules (CRITICAL)
- **Use Native Tools First:** Använd ALDRIG `run_command` med bash-verktyg som `cat`, `grep`, `ls`, eller `sed` för att läsa/söka i filer. Använd ALLTID de inbyggda verktygen `view_file`, `grep_search` och `list_dir`.
- **Sandbox Default:** När `run_command` måste användas (t.ex. för `git`), sätt ALLTID `BypassSandbox: false`. Sandlådan har redan full läs/skriv-åtkomst till arbetsytan.
- **När BypassSandbox behövs:** Endast kommandon som kräver macOS Keychain-åtkomst (t.ex. kodsignering med `codesign`) eller Apple-notarisering (`xcrun notarytool`) ska köras med `BypassSandbox: true`. Målet är att minimera antalet säkerhetsprompter för användaren.
- **Skapa inte temporära filer i `/tmp`:** Använd agentens interna scratch-kataloger vid behov.
