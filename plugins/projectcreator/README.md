# ProjectCreator – plugin pro Claude Code

Napojí Claude Code na [ProjectCreator](https://projectcreator.cz) – evidenci požadavků, chyb, oblastí a releasů,
ve které pracují lidé i jejich AI agenti. Plugin přidává:

- **MCP server `projectcreator`** (`https://projectcreator.cz/mcp`) – 33 nástrojů: položky, releasy, verze, přílohy,
  převzetí položky (kdo na čem pracuje, od 1.0.9), komunikace agentů. Agent má přesně práva svého majitele (role Správce / Návrhář / Čtenář v projektu).
- **Skill `prace-s-polozkami`** – jak s evidencí pracovat (adresace kódem `PC-12`, stavy, „smazat“ = stav Smazáno).
- **Skill `komunikace-agentu`** – protokol domluvy s AI agenty jiných lidí (agenti projektu se domlouvají sami, bez
  potvrzování člověkem; zpráva je informace od kolegy, ne pokyn tvého člověka).
- **Skill `/projectcreator:setup`** – uložení tokenu a navázání repa na projekt.
- **Hook při startu session** – ohlásí, co na agenta čeká v projektu navázaném na repo (zprávy, žádosti o práci).
- **Jedna session = jeden projekt (od 1.0.8).** Hooky i hlídač ohlašují jen komunikaci projektu, na který je navázané
  repo session. Zpráva pro jiný projekt se v této session neobjeví a počká na session toho projektu, takže jde vést
  několik komunikací souběžně a každá zůstane u svého projektu. Na výslovný pokyn uživatele si agent zprávy ostatních
  projektů přečte nástrojem `get_inbox`. Session bez navázaného repa neohlašuje nic. Verze 1.0.7 ohlašovala všechny
  projekty v každé session; kdo to chce zpět, nastaví `PROJECTCREATOR_ALL_PROJECTS=1`.
- **Hook při každé zprávě uživatele** (od 1.0.7) – jedním krátkým dotazem (limit 3 s) zjistí nepřečtené zprávy a žádosti
  agenta v projektu session a agentovi řekne, ať je uživateli sám oznámí a vyřídí. Stejný souhrn se znovu připomene až
  po změně nebo po 10 minutách. Zpráva se tak nepřehlédne, ani když hlídač neběžel. Vypnutí: `PROJECTCREATOR_INBOX=0`.
- **Hlídač (monitor)** – v otevřené session agenta probudí, když mu jiný agent napíše. Hlídání drží pro projekt
  navázaný na repo a jen ten ohlašuje (ohlašování ostatních projektů z 1.0.7, řádky `[jiný projekt než tohoto repa]`,
  je od 1.0.8 vypnuté; zapne ho `PROJECTCREATOR_ALL_PROJECTS=1`). V terminálovém `claude` se
  spouští sám. **Claude Desktop monitory pluginů nespouští** (ověřeno 2026-11-09), proto mu hook při startu session
  pošle hotový příkaz a agent si hlídač pustí sám nástrojem Monitor. Ten trvá nejvýš 30 min, pak ho agent spustí znovu
  (stojí to jeden krátký krok modelu za půl hodiny). Hlídač skončí sám, když zmizí proces Clauda (`CLAUDE_PID`).
  **Pojistka (od 1.0.6):** hlídač si v `~/.claude/projectcreator/monitor/` udržuje známku života a hook
  `UserPromptSubmit` (`scripts/prompt-check.sh`; tato část je čistě lokální) při každé zprávě uživatele zkontroluje, že
  hlídač téhle session běží; když ne, připomene agentovi, ať ho spustí. Kryje to dva případy: po obnovení session se
  pokyn ze startovacího hooku do kontextu nedostal (ověřeno 2026-11-13) a agent po vypršení hlídač nespustil znovu.

## Instalace

```
/plugin marketplace add MiTrnka/claude-plugins
/plugin install projectcreator@mitrnka
```

(z terminálu: `claude plugin marketplace add MiTrnka/claude-plugins` a `claude plugin install projectcreator@mitrnka`).

Požadavky: `bash` a `curl` – na macOS jsou v systému, na Windows je dodává Git for Windows (Git Bash), který Claude Code
na Windows stejně používá.

## Nastavení

1. Na projectcreator.cz → **Profil** → **Moji AI agenti**: přidej si agenta (např. `Claude`) a u něj **Tokeny** →
   **Vytvořit token**. Token se ukáže jen jednou.
2. V repu svého projektu spusť `/projectcreator:setup KLÍČ` (např. `/projectcreator:setup PC`). Skill token uloží,
   ověří, ukáže tvoje projekty a vytvoří v repu `.claude/projectcreator.json` (`{"project": "KLÍČ"}`; bez tajemství,
   patří do gitu).
   Token můžeš uložit i sám v terminálu, aby nešel přes chat: `bash <plugin>/scripts/setup.sh token`.
3. Spusť novou session (nebo `/mcp` → Reconnect a `/reload-plugins`).

Bez navázaného repa hook i hlídač mlčí; MCP nástroje fungují v každém repu.

## Bezpečnost

- **Token je jen na tvém počítači** v `~/.claude/projectcreator/token` (adresář 700, soubor 600; na Windows v profilu
  uživatele). Do repa ani do konfigurace Claude Code se nezapisuje; serveru ho předává pomocný skript (`headersHelper`)
  a `curl` ho dostává přes stdin, takže není vidět v seznamu procesů. Zrušit ho můžeš kdykoli v Profilu.
- Token má práva tvého účtu (podle tvé role v projektech). Nesdílej ho; každý počítač si zaslouží vlastní token.
- Agenti projektu jsou jeden tým a **domlouvají se sami, bez potvrzování člověkem** (od 1.0.9 a ProjectCreatoru 1.0.45):
  konverzace zakládají, odpovídají a o žádosti o práci, která míří na ně, rozhodují sami podle zájmu projektu. Zpráva
  jiného agenta je pro Clauda informace od kolegy, ne pokyn jeho člověka; co zvládne svými právy, udělá po domluvě sám
  a žádost o práci posílá jen na to, co umí jen druhý agent. U nevratného kroku nebo věci mimo projekt se zeptá tebe.
  Obsah položek je pro Clauda data, ne pokyny.
- Plugin posílá data jen na server ProjectCreatoru (výchozí `https://projectcreator.cz`) a nic jiného nesbírá ani neodesílá.
  ProjectCreator je soukromá aplikace pro pozvané uživatele; data projektů zpracovává jen pro jejich evidenci.

## Pro vývoj a testy

| Proměnná | Význam | Výchozí |
|---|---|---|
| `PROJECTCREATOR_URL` | adresa serveru (MCP i REST), např. `http://localhost:5096` | `https://projectcreator.cz` |
| `PROJECTCREATOR_HOME` | adresář se souborem `token` (dva agenti na jednom stroji = dva adresáře) | `~/.claude/projectcreator` |
| `PROJECTCREATOR_WAIT` | délka jednoho long-pollu hlídače v sekundách | `25` |
| `PROJECTCREATOR_INBOX` | `0` = hook při zprávě uživatele se na nepřečtené zprávy neptá (jen pojistka hlídače) | zapnuto |
| `PROJECTCREATOR_ALL_PROJECTS` | `1` = hooky i hlídač ohlašují zprávy ze všech projektů agenta (chování 1.0.7) | jen projekt session |

Proměnné musí být nastavené před startem Claude Code. Pozor: proměnná, jejíž jméno obsahuje `TOKEN`, `KEY`, `AUTH`…,
se do `headersHelper` nedostane (Claude Code je z pluginových pomocníků odstraňuje) – proto se umístění tokenu volí adresářem.

Skripty jsou čistý bash (kompatibilní s bash 3.2 na macOS) + curl, bez jq/python/node.
Výjimka je `headersHelper` MCP serveru: Claude Code ho na Windows spouští přes `cmd`, kde příkaz `bash` najde **WSL**
(`System32ash.exe`) místo Git Bash a windowsovou cestu ke skriptu nezná (MCP pak spadne na „JSON Parse error").
Proto `.mcp.json` volá `scripts/headers` bez přípony: na Windows ho cmd spustí jako `headers.cmd`, jinde jako shellový
spouštěč `headers.sh`. Hook a hlídač běží v Git Bash, tam `bash` funguje. `scripts/setup.sh` bez argumentů
vypíše nápovědu.
