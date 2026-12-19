# Polecenia anymaila w Claude: skille, plugin czy prompty MCP (analiza 2026-12-19)

Pytanie Michała: jak dać użytkownikowi anymaila polecenia w rodzaju `/anymail-campaign-stats X` i `/anymail-create-campaign`, które pytają o brakujące dane z jego workspace'u. Skille czy plugin?

## Odpowiedź w jednym zdaniu

Plugin i skille to nie alternatywa: **plugin jest paczką, skille są jego treścią**. Rekomendacja: jeden plugin `anymail` (już istnieje w tym repo) z 12 skillami-poleceniami i podłączonym serwerem MCP; prompty MCP w aplikacji zostają jako warstwa „bez instalacji" dla klientów spoza Claude.

## Gdzie co działa (stan dokumentacji na 19.12.2026)

| | Claude Code | Claude web i desktop | Cowork | Cursor, VS Code, inne klienty MCP |
|---|---|---|---|---|
| **Plugin** (skille + `.mcp.json`) | tak: `/plugin marketplace add creathinkone/anymail-mcp-server`, polecenia `/anymail:<skill>` | tak: Customize → Plugins → marketplace z GitHuba albo zip; admin Team/Enterprise może go narzucić | tak, tak samo jak w czacie | nie |
| **Pojedynczy skill** (zip) | `.claude/skills/` | Customize → Skills → Upload (każdy plan, wymaga code execution) | przez plugin | nie |
| **Prompt MCP** (z serwera) | tak: `/mcp__anymail__campaign_report` i `/anymail:campaign_report (MCP)` | niepotwierdzone w dokumentacji | niepotwierdzone | tak (wg specyfikacji MCP; zależy od klienta) |
| **Konektor MCP** sam | `claude mcp add` | Customize → Connectors (Free: 1 konektor, Pro/Max/Team/Enterprise) | tak | tak |

Ustalenia, które zdecydowały:

1. **Polecenia z pluginu mają przestrzeń nazw**: skill w katalogu `skills/campaign-stats/` to `/anymail:campaign-stats`. Dotychczasowe skille nazywały się `anymail-report` itd., więc w Claude Code wychodziło `/anymail:anymail-report`. Dlatego w wersji 2.0.0 prefiks zniknął z nazw katalogów. Polecenie, o które prosił Michał, wygląda więc `/anymail:campaign-stats Q1 DACH`, nie `/anymail-campaign-stats` (dwukropek wstawia Claude, nie da się go zmienić bez rezygnacji z pluginu).
2. **Plugin działa dziś także w claude.ai, aplikacji desktop i Cowork**, nie tylko w Claude Code; zdalny serwer MCP z `.mcp.json` jest tam wspierany (lokalne stdio i `bin/` nie). Jedna paczka obsługuje wszystkie powierzchnie Anthropic.
3. **Frontmatter musi zostać przenośny**: przy uploadzie do claude.ai dozwolone są tylko `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools`; inne klucze (`argument-hint`, `arguments`, `disable-model-invocation`) dają twardy błąd. Dlatego skille nie używają `$ARGUMENTS`: Claude Code sam dokleja `ARGUMENTS: <tekst>`, gdy w skillu nie ma placeholdera, a skill mówi „jeśli po poleceniu jest tekst, to jest nazwa kampanii". W claude.ai użytkownik po prostu dopisuje słowa po wybraniu polecenia.
4. **Skill pyta o dane z workspace'u przez narzędzia MCP**: skill to instrukcja, nie kod. Każde pytanie („którzy prospekci?", „z których skrzynek?") skill każe poprzedzić odczytem (`list_prospects`, `list_mailboxes`, `list_campaigns`, `get_campaign_stats` historycznych kampanii) i pokazać użytkownikowi liczby i przykłady do wyboru. Bez podłączonego konektora skill nie ma danych, dlatego plugin podłącza serwer sam.
5. **Prompty MCP** są wersjonowane po stronie serwera (zero instalacji, aktualizacja z wdrożeniem aplikacji), ale w claude.ai nie znalazłem potwierdzenia, że pokazują się w menu `/`; w Claude Code działają. Nadają się na kilka podstawowych przebiegów dla Cursora/VS Code i dla kogoś, kto ma tylko konektor.

Źródła (sprawdzone 19.12.2026, strony bez daty publikacji; strona skilli Claude Code odwołuje się do wersji 2.1.347):
- https://code.claude.com/docs/en/skills (nazwy, frontmatter, argumenty, przestrzeń nazw pluginu)
- https://code.claude.com/docs/en/plugins/components (skille vs `commands/`, MCP w pluginie)
- https://code.claude.com/docs/en/mcp (OAuth przez `/mcp`, prompty MCP jako polecenia)
- https://claude.com/docs/plugins/overview i https://claude.com/docs/plugins/platform-support (pluginy w claude.ai, desktop, Cowork; limity)
- https://claude.com/docs/skills/how-to i https://support.claude.com/en/articles/12512180-using-skills-in-claude (upload skilli, plany, code execution)
- https://support.claude.com/en/articles/11175166-getting-started-with-custom-connectors-using-remote-mcp (konektory, plany)

## Rekomendacja

1. **Plugin `anymail` 2.0.0 jako główna droga** dla Claude Code, Claude web/desktop i Cowork: jedna instalacja daje polecenia i połączenie OAuth (wybór workspace'u i poziomu dostępu w anymailu).
2. **Skille pisane jako polecenia GTM**, każdy samodzielny (działa też wgrany pojedynczo), każdy pyta o braki na danych z workspace'u i nic nie wysyła bez „tak" w rozmowie. Poziom dostępu z OAuth jest drugą barierą: przy Read only polecenia piszące dostają 403 i mówią, czego brakuje.
3. **Prompty MCP w aplikacji: drobna zmiana do decyzji Michała** (aplikacji nie ruszam, pracuje w niej inna sesja). Propozycja w `src/lib/mcp/prompts.ts`:
   - dodać `campaign_stats` (argument `campaign`: nazwa albo id, rozwiązywana przez `list_campaigns`) i `weekly_report` (argument `period`), krótkie wersje skilli;
   - `build_campaign` zacząć od pytania o typ kampanii (sześć typów niżej) i od bazowej skuteczności z własnych zakończonych kampanii;
   - `campaign_report` przyjmować nazwę kampanii, nie tylko uuid (dziś wymaga id).
   Koszt: tekst, bez dostępu do bazy, test `mcp.test.ts` z listą promptów do aktualizacji. Zysk: Cursor/VS Code i sam konektor dostają te same podstawowe polecenia.
4. **Bez osobnego katalogu `commands/`**: skille go zastępują i mogą się ładować same z opisu („jak idzie kampania Q1?"), a `commands/` nie przechodzi do claude.ai jako skill.

## Lista poleceń (plugin 2.0.0)

Perspektywa GTM: tydzień handlowca to zaplanować i wypuścić segment, patrzeć na liczby, odpowiadać, dociskać ciepłych, wysyłać oferty, pilnować listy i skrzynek, raz w tygodniu podsumować.

| Polecenie | Argument | Przebieg pytań i dane z workspace'u | Zapis/wysyłka |
|---|---|---|---|
| `/anymail:create-campaign` | opcjonalnie opis | 0) `get_setup_status`; 1) **jaki typ kampanii**: nowy outbound, re-engagement (kontaktowani bez odpowiedzi), „maybe later", ciepłe konta, sekwencja z ofertą, wydarzenie/trigger; 2) **cel i liczba** (rozmowy, pozytywne odpowiedzi, przeczytane oferty) i ile osób to wymaga, liczone z reply rate i udziału „interested" w 3 ostatnich własnych kampaniach (`get_campaign_stats`), nie z benchmarków; ICP, problem, dowód, jedna prośba, język; 3) **odbiorcy** według typu (`list_prospects` status/q/created_since, `list_replies` neutral, `list_companies` hot/warm, `check_list` dla listy z zewnątrz), liczba + 5 przykładów + pola do personalizacji; 4) **skrzynki** (`list_mailboxes`, DNS, wolny limit dzienny, dni do objęcia całej grupy, `get_plan`); 5) **sekwencja** (liczba maili, kąt każdego, A/B, telefon), każdy mail przez `check_message`; 6) harmonogram; 7) plan w jednej wiadomości → szkic; 8) start | szkic po „dalej", `start_campaign` tylko po wyraźnym „startuj"; potem propozycja standing order na interested |
| `/anymail:campaign-stats <kampania>` | nazwa, fragment albo id | dopasowanie przez `list_campaigns`, przy kilku trafieniach pytanie; `campaign_summary`, `get_campaign_stats`, `get_campaign`, `list_campaign_prospects` (active), `awaiting_reply` dla tej kampanii, `list_offers` | tylko odczyt |
| `/anymail:weekly-report [okres]` | domyślnie 7 dni | aktywne i wstrzymane kampanie obok siebie, `list_replies` interested/neutral od daty, `awaiting_reply`, `list_offers`, `list_companies` hot + `daily_briefing`, problemy skrzynek, `get_plan`; trzy priorytety na następny tydzień | tylko odczyt |
| `/anymail:follow-up [kampania/firma]` | opcjonalnie zawężenie | kto czeka na nas, oferta przeczytana bez odpowiedzi, „maybe later" z terminem, który minął, gorące firmy bez aktywnej sekwencji; użytkownik wybiera, skill pisze szkice z `check_message` | `reply_to_message` tylko zatwierdzone |
| `/anymail:offer <osoba/firma>` | osoba albo firma | `search_prospects`, `get_account_state`, wcześniejsze oferty, pytanie o treść/cenę/ważność, **kto podpisuje** (`list_team`), podgląd `create_offer send:false` | wysyłka `send:true` po „tak" |
| `/anymail:replies [kampania]` | opcjonalnie kampania | `awaiting_reply`, nieprzeczytane w grupach, poprawki klasyfikacji za zgodą | zatwierdzone odpowiedzi |
| `/anymail:research-to-campaign` | lista | `check_list` → pojemność → szkic → `check_message` → zgoda | start po zgodzie |
| `/anymail:import`, `/anymail:mailboxes`, `/anymail:hygiene`, `/anymail:context`, `/anymail:pipeline` | — | bez zmian merytorycznych, tylko nowe nazwy | jak dotąd |

Czego świadomie nie dodałem: osobnego „list-check" (robią to `research-to-campaign` i `hygiene` przez `check_list`), „today" (robi to `context` z `daily_briefing`), filtrowania statystyk po dacie (API go nie ma, raport tygodniowy oznacza wskaźniki kampanii jako „od początku").

## Zmiana łamiąca w 2.0.0

Nazwy skilli straciły prefiks `anymail-`; `anymail-campaign` → `create-campaign`, `anymail-report` → `campaign-stats` + `weekly-report`. Kto wywoływał `/anymail:anymail-report`, zobaczy nowe nazwy po aktualizacji pluginu. Opis w README.

## Czego nie sprawdziłem

- Instalacji pluginu w claude.ai, aplikacji desktop i Cowork na żywo (brak konta z planem w tej sesji); opis pochodzi z dokumentacji.
- Czy prompty MCP z konektora pokazują się w menu `/` w claude.ai.
- Przebiegu poleceń na żywym workspace (checker potwierdza tylko, że każde wymienione narzędzie istnieje: 69 narzędzi, 0 brakujących).
