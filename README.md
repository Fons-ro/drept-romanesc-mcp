<p align="center">
  <a href="https://fons.ro"><img src="assets/fons-logo.png" alt="Fons" width="180"></a>
</p>

<h1 align="center">Fons: MCP pentru dreptul românesc</h1>

<p align="center">
  Legislația și jurisprudența românească în asistentul tău AI: Claude, ChatGPT, Gemini CLI, Cursor, VS Code, Le Chat și LM Studio.<br>
  <b>Nu instalezi nimic.</b> Adaugi o adresă și lucrezi.
</p>

<p align="center">
  <a href="https://fons.ro"><b>fons.ro</b></a> ·
  <a href="https://fons.ro/documentatie">Documentație</a> ·
  <a href="https://fons.ro/ghiduri">Ghiduri</a> ·
  <a href="https://fons.ro/cont/inregistrare">Cont gratuit</a> ·
  <a href="#english">English</a>
</p>

```
https://mcp.fons.ro/mcp
```

---

## De ce

Un asistent AI singur inventează articole, citează forme abrogate și nu știe ce s-a schimbat luna trecută. Cu Fons, asistentul ia textul **din sursele oficiale**, **în forma în vigoare la data care contează** (data faptei, a contractului, a sesizării) și îți dă legătura la sursă pentru fiecare citare.

- **Legea la o dată**: textul verbatim al unui articol, alineat sau literă, la orice dată, cu istoricul și diferențele dintre versiuni.
- **Jurisprudență**: ÎCCJ (RIL, HP, secții), CCR, curți de apel, CEDO (inclusiv executarea hotărârilor împotriva României) și CJUE.
- **Verificarea citărilor**: lipești o cerere sau o întâmpinare, iar Fons spune pentru fiecare citare dacă articolul există la dată, dacă a fost modificat sau abrogat și ce decizii CCR sau ÎCCJ îl privesc.
- **Calculatoare**: dobânda legală, taxa judiciară de timbru, termenul procedural, cursul BNR, actualizarea cu inflația.
- **Skill-uri de redactare**: 64 de metode de lucru: cereri și întâmpinări, contracte pentru firme (închiriere, prestări servicii, împrumut, NDA, cesiune de părți sociale) și acte notariale (succesiune, partaj, procură, vânzare de imobil), toate pe textul legii în vigoare.
- **Date publice**: dosarul de pe portalul instanțelor, firma după CUI (ANAF), achiziții SEAP, Monitorul Oficial, proiecte de lege.

Fons este un instrument de documentare pentru avocați, notari, juriști, consilieri juridici și pentru firmele care își redactează contractele cu AI. Nu oferă consultanță juridică.

## Conectare în 1 minut

1. Fă-ți un [cont gratuit](https://fons.ro/cont/inregistrare) (planul Start: 30 de apeluri pe lună).
2. Adaugă conectorul în aplicația ta:

| Aplicație | Cum |
|---|---|
| **Claude** (claude.ai, Desktop) | Setări → Conectori → Adaugă conector custom → `https://mcp.fons.ro/mcp` |
| **ChatGPT** | **Plugin publicat:** [Fons în ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6b0f3a307a18819182968983138d6e56) → adaugă pluginul (sau manual: Setări → Aplicații / Conectori → `https://mcp.fons.ro/mcp`) |
| **Claude Code** | `claude mcp add --transport http fons https://mcp.fons.ro/mcp` |
| **Gemini CLI** | `gemini mcp add --transport http fons https://mcp.fons.ro/mcp` |
| **VS Code** (Copilot) | Paleta de comenzi → `MCP: Add Server` → HTTP → `https://mcp.fons.ro/mcp` |
| **Cursor / LM Studio** | în `mcp.json`: `{ "mcpServers": { "fons": { "url": "https://mcp.fons.ro/mcp" } } }` |
| **Le Chat** (Mistral) | Connectors → Add Connector → Custom MCP Connector → `https://mcp.fons.ro/mcp` |

3. La prima întrebare se deschide pagina Fons de autentificare: intri în cont și apeși „Permite”.

Pași detaliați pentru fiecare aplicație: [`conectare/`](conectare/).

## Încearcă direct

Copiază una dintre întrebări în asistent, după ce ai conectat Fons:

> **Legea la data faptei**
> Ce prevedea art. 2.517 din Codul civil la 1 ianuarie 2020 și s-a modificat de atunci?

> **Verificarea citărilor**
> Verifică citările din acest proiect de întâmpinare la data de azi și spune-mi ce articole au fost modificate și ce decizii CCR sau ÎCCJ le privesc: *(lipește textul)*

> **Practică judiciară**
> Ce decizii RIL și HP ale ÎCCJ privesc art. 1.357 din Codul civil?

> **Calcule**
> Calculează dobânda legală pentru 25.000 lei între 1 martie 2023 și 31 octombrie 2024.

> **Termene**
> Care e ultima zi pentru apel dacă hotărârea s-a comunicat pe 19 decembrie 2026?

Mai multe exemple, cu ce răspunde Fons: [`exemple/`](exemple/).

## Uneltele

Asistentul alege singur unealta potrivită. Lista completă, cu explicații: [`unelte.md`](unelte.md).

| Domeniu | Unelte |
|---|---|
| Legislație la zi și istoric | `cauta_legislatie`, `articol_la_data`, `istoric_articol`, `compara_versiuni`, `cronologie_act`, `rezolva_citare`, `concordanta_numerotare`, `acoperire` |
| Monitorul Oficial și procesul legislativ | `monitorul_oficial`, `istoria_legii`, `proiecte_legislative`, `transpunere_ue` |
| Jurisprudență | `cautare_jurisprudenta`, `decizie`, `decizie_detaliu`, `decizii_pentru_articol`, `statistici_dosare` |
| CEDO și CJUE | `cedo_cautare`, `cedo_detaliu`, `cedo_executare`, `cjue_cautare`, `cjue_detaliu` |
| Verificarea citărilor | `verifica_citari`, `verifica_lista_citari`, `confirma_citat`, `lista_verificare`, `ghid_situatii` |
| Calculatoare | `dobanda_legala`, `taxa_timbru`, `termen_procedural`, `curs_bnr`, `actualizare_inflatie` |
| Dosare și date publice | `dosar_portal`, `portal_solutii`, `firma_anaf`, `formulare_anaf`, `achizitii_publice`, `acte_locale` |

## Planuri

Toate planurile au toate uneltele; diferă doar numărul de apeluri pe lună. O întrebare obișnuită folosește 3–8 apeluri.

| Plan | Preț | Apeluri pe lună |
|---|---|---|
| Start | gratuit | 30 |
| Practică | 20 €/lună | 300 |
| Profesional | 100 €/lună | 2.000 |
| Cabinet | 200 €/lună | 5.000, cu suport prioritar |

Prețul afișat este prețul final. Detalii: [fons.ro](https://fons.ro).

## Ce e în acest repo

Documentația publică a conectorului: cum te conectezi, ce unelte are, exemple și fișierul pentru [registrul oficial MCP](https://registry.modelcontextprotocol.io) (`server.json`). Serverul rulează la `https://mcp.fons.ro/mcp`; codul lui și bazele de date nu sunt publice.

Ai găsit o problemă sau vrei o sursă nouă? Deschide un [issue](../../issues) sau scrie la contact@fons.ro.

---

## English

**Fons is a remote MCP server for Romanian legal research.** Connect any MCP-compatible assistant (Claude, ChatGPT, Gemini CLI, Cursor, VS Code, Le Chat, LM Studio) to `https://mcp.fons.ro/mcp` and sign in with a free Fons account (OAuth). Nothing to install.

- **Point-in-time legislation**: the verbatim text of any article as in force on a given date, with history and diffs between versions.
- **Case law**: High Court of Cassation and Justice (including uniformity rulings), Constitutional Court, courts of appeal, ECHR (including execution of judgments against Romania) and CJEU.
- **Citation checking**: paste a brief, and Fons reports for each citation whether the provision exists on the date, whether it was amended or repealed, and which constitutional or supreme court decisions affect it.
- **Calculators**: statutory interest, court fees, procedural deadlines, BNR exchange rates, inflation adjustment.
- **Public records**: court case files, company data by tax ID, public procurement, Official Gazette, draft laws.

Also available as a [ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b0f3a307a18819182968983138d6e56). Plans: Start (free, 30 calls/month), Practică (€20/month, 300 calls), Profesional (€100/month, 2,000 calls), Cabinet (€200/month, 5,000 calls). Prices are final. Accounts and logs are kept in the EU. Not legal advice.

---

<p align="center"><sub>Fons · Netwise Media SRL, România · <a href="https://fons.ro/termeni">Termeni</a> · <a href="https://fons.ro/confidentialitate">Confidențialitate</a></sub></p>
