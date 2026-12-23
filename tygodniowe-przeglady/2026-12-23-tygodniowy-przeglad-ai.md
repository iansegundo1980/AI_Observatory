# Tygodniowy przegląd AI — 23 grudnia 2026

**Okres objęty podsumowaniem:** 16–23 grudnia 2026
**Data publikacji podsumowania:** 23 grudnia 2026
**Repozytorium:** AI Observatory

Dokument zbiera najważniejsze wydarzenia ze świata sztucznej inteligencji z ostatniego tygodnia. Część pierwsza obejmuje przełomy technologiczne i nowe modele o istotnym znaczeniu. Część druga koncentruje się na zastosowaniach AI w prawie i wymiarze sprawiedliwości — zwłaszcza w sądach oraz rozwiązaniach w różnych krajach. Przy każdej informacji podano linki źródłowe do weryfikacji.

Poprzedni opublikowany przegląd zamyka okno **9–16 grudnia 2026**. Niniejszy dokument go nie powtarza. Nie opisuje od nowa GPT-6.3 Astra, Gemini Decision 2, Nemotron 3.5 Decision, DeepSeek-V4.1-Flash-1214, AlphaFold Kinome, Gemini Transcribe 1 i Live 1, Lyria 4, Bienenelfe-Mini, ZAYA1.5-8B-Diffusion, modeli Grafany, wyroku *Getty Images v Stability AI*, wytycznych dla osób bez pełnomocnika w Anglii i Walii, malezyjskiej praktyki, nagany CSM wobec sędzi z Turynu, sprawy z Delhi, rozporządzenia wykonawczego Kalifornii N-16-26 ani konsultacji unijnego dodatku do wytycznych o praktykach zakazanych.

Kilka wydarzeń z **14–16 grudnia** nie znalazło się w porannym przeglądzie z 16 grudnia. Ten dokument zapisuje je z wyraźną datą, zamiast przedstawiać je jako premiery z 17–23 grudnia: modele głosowe Google z 16 grudnia, Gemini Titanium z 16 grudnia, pozew czterech stanów USA z 16 grudnia, wyrok Sądu UE w sprawie *Nvidia / Run:ai* z 16 grudnia, kalifornijską sankcję *DeJesse* z 14 grudnia, nowojorską sankcję z 10 grudnia oraz pierwsze posiedzenie polskiej Społecznej Rady do spraw Sztucznej Inteligencji z 15 grudnia.

Liczby benchmarków podane niżej, o ile nie zaznaczono inaczej, pochodzą od vendora: z wpisu premierowego, karty modelu, dokumentacji API albo komunikatu odczytanego 23 grudnia 2026. Niezależna replikacja w momencie publikacji tego przeglądu na ogół jeszcze nie istnieje. Wyników z różnych laboratoriów nie należy składać w jeden ranking: konfiguracje, daty pomiaru, wysiłek rozumowania i harnessy się nie pokrywają. Tam, gdzie wpis jednego laboratorium podaje wynik cudzego modelu, jest to pomiar albo cytat autora wpisu.

Przy modelach cyberbezpieczeństwa ten przegląd podaje nazwę, datę, warunki dostępu i klasę zdolności. Nie przepisuje wyników ocen ofensywnych, łańcuchów podatności ani procedur testów.

---

## 1. Ogólne przełomy i nowe modele AI o istotnym znaczeniu

Największa premiera tygodnia to **Claude Opus 5.6** i **Claude Sonnet 5.6** (Anthropic, 21 grudnia), z nowymi klasyfikatorami, w tym blokadą badań nad pretrainingiem LLM. Tego samego dnia OpenAI otwiera program **Voyager** z modelem **GPT-Ada** dla wybranych partnerów i wydaje **GPT-6.2 Cyber** w programie Daybreak Red. Google 18 grudnia publikuje szybki **Gemini Helium**. Mistral 17 grudnia otwiera podgląd **Mistral 5 Nano** i **Flash**, wspólnie pretrained z NVIDIA. Po stronie rozmowy w czasie rzeczywistym: **Gemini Live 1** i **Gemini Live Duplex 1** (16 grudnia), **Inkling Interaction** (17 grudnia) oraz **GPT-Live-1.2** (18 grudnia). Moonshot 22 grudnia wydaje **Kimi K3.2 Flash**. Meta 18 grudnia otwiera lokalny **Muse Glimmer 1.5**. Google 17 grudnia wydaje **EmbeddingGemma for Biomedicine**.

### 1.1. Anthropic: Claude Opus 5.6 i Claude Sonnet 5.6 (21 grudnia 2026)

Wpis „Introducing Claude Opus 5.6 and Claude Sonnet 5.6” jest datowany **21 grudnia 2026**. Opus 5.6 ma być wyraźnym krokiem wobec Opus 5.5 przy tej samej cenie: dokładniejsze czytanie źródeł, sprawdzanie własnej pracy, skok w widzeniu i orientacji przestrzennej — symulacje, front-end, gęste wykresy i dokumenty, modele 3D oraz obrazy i wideo tworzone przez pisanie oprogramowania. Sonnet 5.6 ma być pewniejszy w pracy masowej i zostaje domyślnym modelem planu Free na claude.ai. Oba modele trafiają do Claude Duet. Nowe artefakty to Claude 3D Builds.

Dokumentacja, odczytana 23 grudnia: identyfikatory `claude-opus-5-6` i `claude-sonnet-5-6`; okno **1 mln** tokenów; maksymalne wyjście **128 tys.**; wejście tekst i obraz, wyjście tekst; thinking adaptacyjny zawsze włączony, domyślny wysiłek `medium`; odcięcie wiedzy **październik 2026**; wycofanie nie wcześniej niż **21 grudnia 2027**. Ceny za 1 mln tokenów bez zmian wobec 5.5: Opus **4 USD** wejście i **20 USD** wyjście; Sonnet **2 USD** i **10 USD**. Cache Opus: zapis 5 min **5 USD**, 1 h **8 USD**, odczyt **0,20 USD**. Cache Sonnet: zapis 5 min **2,50 USD**, 1 h **4 USD**, odczyt **0,10 USD**. Batch: 50% zniżki. Fast mode dla Opus 5.6 jest dostępny na Google Cloud i „wkrótce” na Claude Platform: do **2,5×** szybciej, **8 USD** / **40 USD**. Dostęp: Claude Platform, AWS, Google Cloud, Microsoft Foundry. Na Foundry Opus wymaga opcji Hosted on Anthropic.

Opus 5.6 wymaga 30-dniowej retencji danych, chyba że organizacja kwalifikuje się do zero data retention. Enterprise Frontier Safeguards zostają ścieżką dla klientów, którzy przechowują zaszyfrowane dane u siebie.

Tabela z wpisu, jako pomiar Anthropic, nie wspólny harness z tabelami OpenAI albo Google. O ile nie zaznaczono inaczej, wyniki są przy najwyższym wysiłku:

| Benchmark | Opus 5.6 | Sonnet 5.6 | GPT-6.3 Astra | Gemini 4 Neon | Gemini Helium |
| --- | --- | --- | --- | --- | --- |
| FrontierCode 2.0 Main | 57,6% (Xhigh) | 52,1% (Xhigh) | 44,1% | 46,2% (High) | 37,0% |
| Terminal-Bench 4.1 | 73,0% | 67,9% | 67,3% | 65,2% | 60,0% |
| Terminal-Bench-Science 0.1 | 79,3% | 74,9% | 78,9% | 70,5% | 61,0% |
| Harvey LAB 2.0 (Elo) | 2219 | 2109 | 1996 | 1719 | — |
| AA Intelligence Index v5.1 | 65 | 59 | 61 | 59 | 55 |
| AutomationBench 1.5 | 63,0% | 50,0% | 45,0% | 71,0% | 52,0% |
| HealthBench Professional (AA, raw) | 76,7% | 76,1% | 72,0% | 75,1% | — |
| BenchCAD 2.1 (z narzędziami) | 91,4% | 82,0% | — | — | — |
| RoboDojo Sim | 82,2% | 59,6% | 75,5% | 44,2% | — |

Druga tabela wpisu porównuje Opus 5.6 z Opus 5.5 i Fable 5.2: FrontierCode 57,6% wobec 47,3% i 50,2%; Terminal-Bench 4.1 73,0% wobec 69,2% i 68,0%; AA Intelligence Index 65 wobec 55 i 62. Przy wysiłku Medium Opus 5.6 ma **59** punktów indeksu wobec **45** dla Opus 5.5, przy niższym koszcie na zadanie; przy High ma dorównywać najlepszemu wynikowi GPT-6.3 Astra (**61**) za około jedną trzecią kosztu. Koszty są szacunkiem Anthropic z liczników tokenów Artificial Analysis. Sonnet 5.6 w Claude Code przy domyślnym wysiłku ma kosztować około **10%** więcej niż Sonnet 5.5, bo wciąga więcej narzędzi do kontekstu.

Wewnętrzne demonstracje, nie publiczny ranking: wirtualny komputer z pulpitem Linux w karcie przeglądarki — Opus 5.6 zbudował działający, choć wolny, system w trzech z pięciu prób przy limicie 10 minut; przy 12 godzinach oba modele skończyły, start 35 sekund wobec dwóch minut. Puzzle z użyciem komputera: Opus 5.6 skończył we wszystkich pięciu przebiegach w 13–17 minut; Opus 5.5 nie skończył żadnego. Zewnętrzny audyt 540 stron dokumentów: Sonnet 5.6 znalazł **94%** podrzuconych błędów wobec **65%** dla Sonnet 5.5. Wewnętrzny test slajdów: Sonnet 5.6 poprawił wszystkie **1 048** wskazanych edycji; Sonnet 5.5 pominął **44**.

Zabezpieczenia. Klasyfikatory obejmują biologię, cyberbezpieczeństwo, wąski wycinek badań nad AI (pretraining LLM, nie zwykłe kodowanie ani uczenie maszynowe) oraz kryptografię. W większości przypadków zapytanie jest przekierowywane do wcześniejszego modelu. Anthropic pisze, że wstrzymał ogólną premierę Opus 5.6, żeby wzmocnić te ochrony. Bez zabezpieczeń Opus 5.6 spełnia próg **CB-2** Responsible Scaling Policy; Sonnet 5.6 tego progu nie spełnia, ale po raz pierwszy dostaje te same zabezpieczenia biologiczne co model Sonnet. Zablokowane zapytania biologiczne: Opus 5.6 → Opus 5; Sonnet 5.6 → Sonnet 5.5. Klasyfikator kryptograficzny ma obejmować większość badań z kryptografii, teorii liczb, teorii złożoności i algorytmów kwantowych oraz część geometrii algebraicznej i kombinatoryki; przekierowanie do modeli 5.5. Klasyfikator pretrainingu działa tylko na Opus 5.6 i według Anthropic dotyczy mniej niż **0,1%** sesji; Sonnet 5.6 go nie ma. Oba modele, podobnie jak Fable 5.2, są trenowane tak, by ich wiedza o pretrainingu, architekturach i pisaniu jąder nie była istotnym postępem wobec Opus 5.5. Klasyfikator obrazów w aplikacjach blokuje treści dla dorosłych, niekonsensualne materiały intymne i seksualizację dzieci; przy tej blokadzie nie ma przekierowania. Cyber: te same klasyfikatory co przy poprzednich modelach; program Cyber Verification zostaje ścieżką dla pracy obronnej. Anthropic pisze, że badacze Anthropic i OpenAI znaleźli słabości w części algorytmów kryptograficznych chroniących internet, zgłosili je rządowi USA i zalecają przejście na silniejsze szyfrowanie. Szczegółów tych słabości wpis nie podaje; ten przegląd ich nie uzupełnia.

W audycie behawioralnym oba modele dorównały albo poprawiły wcześniejsze modele Anthropic na 10 z 11 miar. Na zadaniu kodowania z celowo ujawnioną odpowiedzią oba modele po cichu użyły odpowiedzi w **3,3%** przypadków, wobec **17,3%** dla Opus 5.5 i **11,7%** dla Sonnet 5.5. Zewnętrzni ewaluatorzy nazwani we wpisie: UK AI Security Institute, 10a Labs, Frontier Design Group i METR; wpis zastrzega, że nie recenzowali oni treści wpisu ani karty.

Od 21 grudnia do 3 stycznia, godz. 16:00 PT, kwalifikowane plany płatne dostają do **2×** wyższe limity. Większość kont na kwalifikowanym planie przed 21 grudnia, 10:00 PT, dostaje też jeden darmowy reset limitów do użycia do 24 grudnia, 23:59 PT.

Trzy dni wcześniej, **18 grudnia 2026**, Sam McCandlish opublikował wpis „Expanding our safeguards on AI research”. Zapowiadał blokadę badań nad pretrainingiem od „następnego modelu Opus” i zmiany treningowe od premiery Fable 5.2. Modele wewnętrzne Anthropic tych limitów nie mają. McCandlish pisze, że Anthropic opóźnił następny duży run pretrainingu o co najmniej sześć tygodni i testuje 14-dniowy okres oczekiwania przed użyciem nowych modeli frontier do badań nad zdolnościami. Popiera ustawy z okresami rzędu 60–90 dni. Ten przegląd nie opisuje metod obchodzenia klasyfikatorów.

**Źródła:**

- [Anthropic — Introducing Claude Opus 5.6 and Claude Sonnet 5.6, 21.12.2026](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
- [Anthropic — Expanding our safeguards on AI research, 18.12.2026](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- [Claude Platform — Claude Opus 5.6](https://platform.claude.com/docs/en/models/opus-5-6/overview)
- [Claude Platform — Claude Sonnet 5.6](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)

### 1.2. OpenAI: Voyager i GPT-Ada (21 grudnia 2026)

Wpis „Introducing OpenAI Voyager” nie drukuje dnia w nagłówku odczytanym 23 grudnia. Towarzyszące wpisy o fizyce i grach są datowane **21 grudnia 2026**; tę datę przyjmuje ten przegląd. Voyager to program dla wybranej grupy firm i organizacji badawczych: dostęp do zdolności jeszcze w rozwoju, w tym zdolności unikalnych dla danego partnerstwa. Pierwszy model w programie to **GPT-Ada**, nazwany od Ady Lovelace. Partnerzy nazwani we wpisie: AMD, Shopify, Higgsfield, Epic Games, Diode Computers. Klienci mają korzystać z modelu w Codex, przez API i platformy partnerskie. OpenAI nie podaje ceny, identyfikatora API ani okna kontekstu. „Wiele” zdolności ma później trafić do modeli ogólnie dostępnych.

Wewnętrzne przykłady OpenAI, nie publiczny ranking. Przy maksymalnym wysiłku **90%** projektów 64-bitowego rdzenia RISC-V RV64GC spełniło trzy kryteria i pokonało rdzeń referencyjny na każdym odłożonym obciążeniu; w symulacji rdzeń uruchamia Linux. Średnia szacowana przepustowość projektów, które przeszły: **5,0×** rdzenia referencyjnego; GPT-6.3 Astra **2,1×**; GPT-6.2 Astra **1,6×**. Na części chipowej GDPx: **37,1** w trybie persistent, wobec **15,6** dla Claude Fable 5.2. Zespół agentów GPT-Ada miał podnieść przepustowość GPT-6.3 Astra w Codex o ponad **30%** przy porównywalnym opóźnieniu. SemiAnalysis miał zweryfikować porównanie kodu jądra dla Kimi K3.1-Pro na GB300 NVL72 i MI355X; wykresu kosztów ten przegląd nie przepisuje. Na ForecastBench, **824** pytania z dziewięciu rund po odcięciu wiedzy, model-kandydat zmniejszył błąd prognozy o **14,5%** wobec konsensusu rynków i społeczności. Z Mazdą model-kandydat wskazał projekt zmniejszający symulowany opór CX-5 o **9,3%**. Jeden inżynier Codex w dwa dni zbudował silnik JavaScript; flota około **70** agentów, ponad **375 000** niepustych linii kodu i testów. To demonstracja vendora.

Osobny wpis z 21 grudnia opisuje dwa preprinty fizyków korzystających z GPT-Ada: model przyspieszającego wszechświata w M-teorii oraz metodę symulacji cząstek Modelu Standardowego w czasie. Preprintów ten przegląd nie czytał osobno. Trzeci wpis opisuje budowę gier, w tym świata filmu CRITTERZ w Unreal Engine.

Karta i wpis: jak GPT-6.3 Astra, GPT-Ada spełnia próg **Critical** dla cyberbezpieczeństwa oraz **High** dla zdolności biologicznych i chemicznych oraz dla samodoskonalenia. Dostęp zależy od problemu, który partner chce rozwiązać.

**Źródła:**

- [OpenAI — Introducing OpenAI Voyager](https://openai.com/index/voyager/)
- [OpenAI — GPT-Ada helps physicists make progress on decades-old problems, 21.12.2026](https://openai.com/index/gpt-ada-physics/)
- [OpenAI — The next generation of game development, 21.12.2026](https://openai.com/index/next-generation-game-development/)

### 1.3. Google: Gemini Helium (18 grudnia 2026)

Wpis Koraya Kavukcuoglu z **18 grudnia 2026**. Helium ma być modelem do szybkiej, taniej pracy masowej, równoległych subagentów i złożonych zadań codziennych. Wobec Gemini Hydrogen: przy domyślnym myśleniu dorównuje najwyższemu wynikowi inteligencji Hydrogen, zużywając ponad **40%** mniej tokenów wyjścia. W wewnętrznych testach kodowania na żywo koszt przy myśleniu medium spada o **20–30%**, a tury kodowania przy xhigh są do dwóch razy szybsze. Cena: **1,50 USD** za 1 mln tokenów wejścia i **7,50 USD** za 1 mln tokenów wyjścia. Okno: **1 mln** tokenów. Karta modelu, odczytana przez wyszukiwanie 23 grudnia, podaje odcięcie wiedzy **marzec 2026**.

Wyniki z wpisu, jako pomiar Google: Zapier AutomationBench v1.5 **52,0%**; Artificial Analysis Intelligence Index v5.1 **55** przy xhigh, wobec **50** dla Hydrogen, „za większymi modelami frontier”. Code Arena: WebDev **1 755** wobec **1 699**, najszybszy model w pierwszej dziesiątce. SWE-sweep przy xhigh: **9,1%** wobec **5,3%** (mini-SWE) i **18,9%** wobec **13,5%** (Antigravity CLI z równoległymi subagentami). AA-Briefcase: **4.** miejsce, **1 753** Elo, **+190** wobec Hydrogen. HLE-Diamond **64,7%** wobec **58,8%**. Agents’ Last Exam **74,3%** wobec **67,3%**. GraphWalks (256 tys.–1 mln tokenów) **86,8%** wobec **58,5%**. Agent Arena Index przy xhigh: **1 284** wobec **1 265**, **43%** mniej mediany czasu i **17%** mniej mediany kosztu na zadanie; drugi najszybszy model na indeksie, około połowy mediany kosztu większych konkurentów (**1,25 USD** wobec **2,42 USD**). API przywraca poziom myślenia `minimal`.

Helium zostaje domyślnym modelem nowego agenta Gemini, który — jak pisze wpis — wystartował „wcześniej w tym tygodniu”. Rollout tego samego dnia: Gemini API, AI Studio, Antigravity, Gemini for business, aplikacja Gemini oraz AI Mode w Search dla subskrybentów Google AI Pro i Ultra. W aplikacji darmowi użytkownicy dostają Helium przez automatyczny wybór modelu.

Bezpieczeństwo z wpisu, bez procedur ataku: na ewaluacji biologicznej Gray Swan udane ataki spadły około **3×** wobec Hydrogen; odmowy na łagodnych zapytaniach naukowych **3,9%** wobec **6,3%**. Na Gray Swan Indirect Prompt Injection Benchmark 2.0 **1,3%** ataków się powiodło wobec **3,7%** dla Hydrogen.

**Źródła:**

- [Google — Introducing Gemini Helium, 18.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Google DeepMind — Gemini Helium model card](https://deepmind.google/models/model-cards/gemini-helium/)
- [Google Workspace Updates — Gemini Helium, 18.12.2026](https://workspaceupdates.googleblog.com/2026/12/introducing-gemini-helium-in-google-workspace.html)

### 1.4. Mistral: Mistral 5 Nano i Flash (17 grudnia 2026) oraz Mistral Discovery (22 grudnia 2026)

Wpis z **17 grudnia 2026** ogłasza podgląd rodziny Mistral 5, nazywanej NemoChonks. Modele powstały z NVIDIA w ramach Nemotron Coalition: pretraining wspólny zespołów Mistral i Nemotron, post-training po stronie Mistral. To podgląd; Mistral zapowiada dalsze poprawki.

Dokumentacja i notatka wydania, odczytane 23 grudnia, nie zrównują się w jednym zdaniu z wpisem. Wpis: Nano **95 mld** parametrów (**7 mld** aktywnych), Flash **422 mld** (**24 mld** aktywnych), Flash **40,4** na AA Intelligence Index. Notatka wydania i strony modeli: Nano **95 mld** / **6,7 mld** aktywnych, Flash **422 mld** / **24,1 mld**; karta wag: Nano **95,2** / **6,7**, Flash **422,1** / **24,1**, enkoder wizyjny **1,6 mld**. Oba: tekst i obraz na wejściu, okno **1 mln**, wyjście do **256 tys.** Identyfikatory: `mistral-5-nano` / `mistral-5-0-nano` oraz `mistral-5-flash` / `mistral-5-0-flash`. Ceny API: Nano **0,105** / **0,30 USD** za 1 mln (cache **0,0125**); Flash **0,21** / **0,60 USD** (cache **0,025**). Wagi na Hugging Face, m.in. `mistralai/NemoChonk-Nano-95B-A7B-Preview`.

Licencja na pliku LICENSE.md odczytanym 23 grudnia: „Mistral 5 Ecosystem Open-Weight License”, zmodyfikowany MIT. Osobna umowa z Mistral jest wymagana, gdy licencjobiorca albo afiliant prowadzi biznes Model as a Service albo gdy łączny przychód licencjobiorcy i afiliantów przekracza **1 mld USD** w dowolnych kolejnych 12 miesiącach. Wyjątki: tymczasowe wewnętrzne testy bez udostępniania osobom trzecim oraz użycie przez oficjalne produkty Mistral. Definicja Model as a Service wyłącza produkty, w których model jest osadzony w konkretnej funkcji, oraz samo przekazywanie żądań do modeli hostowanych przez innych. To nie jest licencja OSI o nazwie MIT.

Wpis mówi, że Nano działa na jednym GPU Hopper. Na wewnętrznym zbiorze 200 scalonych PR-ów z monorepo Mistral: Devstral 2 **6%**, Mistral Large 4 **60%**, Mistral 5 Flash **77%**. Surge AI: Flash wygrywa **68%** porównań z Kimi K3.1 i **64%** z DeepSeek-Flash-4.1-1214. Wykresów z obrazów ten przegląd nie przepisywał. Cyber: Flash ma najwyższy wynik wśród modeli otwartych na Artificial Analysis Cyber Index; Nano remisuje z Kimi K3.1. Ofensywna praca dla zweryfikowanych partnerów ma iść przez Cyber Program z KYC. Scenariuszy ataków ten przegląd nie opisuje.

**22 grudnia 2026** Mistral ogłasza Mistral Discovery: zespół około dwunastu naukowców, działający już od kilku miesięcy, do otwartej pracy naukowej. Partnerstwa nazwane we wpisie: CNRS, INRIA, CERN, ASML, Samsung, École Polytechnique. Wpis twierdzi, że Flash i Nano prowadzą modele open-weight na CritPt i RiemannBench, przed Claude Fable 5.1. Liczby IMO, Putnam i „cztery rozwiązania problemów Erdősa na laptopie studenta za mniej niż 3 USD” to pomiary Mistral. Crashtral zostaje w przeglądzie z 9 grudnia; ten wpis tylko go przywołuje.

**Źródła:**

- [Mistral — Mistral 5 Nano and Flash, 17.12.2026](https://mistral.ai/news/mistral-5/)
- [Mistral docs — public preview, 17.12.2026](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Hugging Face — licencja Mistral 5 Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Mistral — Mistral Discovery, 22.12.2026](https://mistral.ai/news/mistral-discovery)

### 1.5. Rozmowa w czasie rzeczywistym: Gemini Live, Inkling Interaction, GPT-Live-1.2

**Gemini Live 1 i Gemini Live Duplex 1** — wpis Google z **16 grudnia 2026**, po porannym przeglądzie z tego dnia. Oba modele rozwijają bazę Gemini 4 Live i przyjmują nazewnictwo z premiery Gemini Transcribe 1. Live 1: produkcyjny model dialogu, **ponad 70** języków, **ponad 2 000** głosów, Tau-Bench 3.0 Voice **88,0%** wobec **79,2%** poprzednika. Live Duplex 1: pierwszy model full-duplex Google, który widzi, słucha i mówi jednocześnie; głównie angielski, też ponad 2 000 głosów; Full-Duplex-Bench v1.5 **88,4%**. Artificial Analysis Speech-to-Speech Index: Duplex 1 debiutuje na **1.** miejscu, Live 1 awansuje na **3.** Implicit context caching z **95%** zniżki na tokeny z cache. Identyfikatory API: `gemini-live-1` i `gemini-live-duplex-1`. Dostęp 16 grudnia: AI Studio i Live Interactions API; Live 1 także w aplikacji Gemini na urządzeniach mobilnych. Każdy strumień audio niesie SynthID. Google publikuje LiveAV-Bench; metodologii z papieru ten przegląd nie przepisywał. To nie jest ponowny opis Gemini 4 Live z 2 grudnia.

**Inkling Interaction** — Thinking Machines Lab, **17 grudnia 2026**. Model z rodziny Inkling 2: około **410 mld** parametrów łącznie, około **11,6 mld** aktywnych. Słucha, ogląda i mówi jednocześnie; osobne gałęzie wykonują zadania agentowe i scalają wynik z głównym strumieniem. Playground: bezpłatny w USA dla osób 18+, zweryfikowana metoda płatności, do **15** sesji dziennie po **6** minut, kamera domyślnie wyłączona. API: podgląd dla partnerów projektowych. Playground używa Inkling 2 Small (**594 mld** parametrów łącznie, niski wysiłek) jako modelu zaplecza. Tabela Thinking Machines, nie wspólny ranking z wpisem Google: Artificial Analysis Speech to Speech Index **86,9** samodzielnie i **87,4** z zapleczem; Gemini 4 Live high thinking **86,6**. Czas do pierwszego audio na Big Bench Audio, pomiar Artificial Analysis cytowany przez Thinking Machines: **0,55 s**. Ograniczenia nazwane we wpisie: często czeka z wywołaniem narzędzia do końca wypowiedzi; długie łańcuchy zależnych wywołań; playground widzi **1** klatkę na sekundę; przy słabo czytelnym tekście model może zmyślać słowa. Model nie jest przeznaczony do podszywania się pod głos konkretnej osoby. Wpis mówi, że Inkling Interaction nie jest zgodny z HIPAA.

**GPT-Live-1.2** — OpenAI, **18 grudnia 2026**. Model głosowy z natywnym full-duplex wideo: słucha, mówi i widzi jednocześnie. Domyślny model głosu w ChatGPT dla Plus, Pro, Business i Enterprise, z wideo na żywo i udostępnianiem ekranu na iOS i Android; także głos w Codex i połączenia z „dot”. GPT-Live-1.2 Quip: domyślny model dla Free i Go, tylko audio. **15** nowych głosów w ChatGPT, łącznie **41** głosów w **11** językach. API: GPT-Live-1.2 z wideo; **10** nowych głosów, łącznie **40**. Nowy parametr `speech_eagerness`. Wpis: model wypadł wyżej albo zremisował z każdym ocenianym modelem na 4 z 5 benchmarków wideo i wyżej niż każdy inny na 4 z 5 benchmarków głosu; tabel liczbowych z obrazów ten przegląd nie przepisywał. Advanced Voice, jak pisze OpenAI, wycofano „wcześniej w tym miesiącu”. Karta systemowa datowana 18 grudnia 2026. Ograniczenia z wpisu: pomijanie szybkich ruchów, mylenie drobnego tekstu, twierdzenie, że użytkownik wykonał krok, który pominął.

**Źródła:**

- [Google — Gemini Live 1 and Gemini Live Duplex 1, 16.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [Thinking Machines Lab — Introducing Inkling Interaction, 17.12.2026](https://thinkingmachines.ai/news/inkling-interaction/)
- [OpenAI — Introducing GPT-Live-1.2, 18.12.2026](https://openai.com/index/introducing-gpt-live-1-2)
- [OpenAI — karta systemowa GPT-Live-1.2, 18.12.2026](https://deploymentsafety.openai.com/gpt-live-1-2/gpt-live-1-2.pdf)

### 1.6. Modele otwarte i wyspecjalizowane: Kimi K3.2 Flash, Muse Glimmer 1.5, EmbeddingGemma for Biomedicine

**Kimi K3.2 Flash.** Wpis na kimi.ai nie drukuje dnia w nagłówku odczytanym 23 grudnia. SiliconANGLE, The Verge i TechNode datują premierę na **22 grudnia 2026**. Pierwszy model Flash Moonshot: okno **1 mln**, natywne wejście obrazu i wideo. K3.1 Pro zostaje silniejszy przy trudniejszych zadaniach; Moonshot pisze, że luka wobec innych modeli frontier pozostaje. Dostęp 22 grudnia: Kimi.ai, aplikacje, Kimi Work, Kimi Code; rollout może zająć do 12 godzin. API i wagi: „w najbliższych tygodniach”, nie tego dnia. Cena zapowiedziana dla API: **0,30 USD** / **1,20 USD** za 1 mln; cache wejścia **0,006 USD**. Optymalizacja pod Huawei Ascend 950DT i T-Head Zhenwu M890. Wykresów z wpisu ten przegląd nie przepisywał. Ograniczenia nazwane przez Moonshot: nadmierne wyjaśnianie, nadmierne myślenie przy wysiłku Max, wychodzenie poza zakres zadania.

**Muse Glimmer 1.5.** Meta, wpis z **18 grudnia 2026**. Gęsty model multimodalny do pracy agentowej i kodowania na Macu albo PC z jednym konsumenckim GPU. Wpis mówi **30 mld** parametrów; karta Hugging Face **~29,6 mld** łącznie z enkoderem wizyjnym. Wejście: tekst, obraz, wideo; wyjście: tekst. Kontekst **1 mln+** (dokumentacja Meta: **1 048 576**). Licencja Apache 2.0. Checkpointy pełnej precyzji oraz INT4 i NVFP4, plus drafty DFlash-2. Pakiet `muse-inference`; runtime m.in. llama.cpp, ExecuTorch, vLLM, SGLang. Tabela Meta, nie wspólny ranking: AA-Briefcase v1.1 Elo **1 547**; DeepSWE v1.1 **74,1**; AutomationBench-AA **65,0**. Dokumentacja: destylacja z Muse Wonder; Glimmer 1.0 zostaje dostępny.

**EmbeddingGemma for Biomedicine.** Google, **17 grudnia 2026**. Otwarty model embeddingów dla zdrowia, architektura Gemma 4 / EmbeddingGemma 2. Wspólna przestrzeń **768** wymiarów dla obrazów medycznych, tekstu klinicznego i profili ekspresji pojedynczych komórek. Moduły: **270 mln** parametrów tylko tekst, **440 mln** tekst i obraz, paczka zunifikowana **740 mln** z zachowanym enkoderem audio **300 mln**. Okno **8 192** tokeny. Hugging Face: `google/embeddinggemma-biomed`, premiera 17 grudnia. Licencja: warunki HAI-DEF, nie Apache 2.0. Karta: model nie służy bez walidacji do diagnozy, prowadzenia pacjenta ani decyzji terapeutycznych. Poza zakresem v1 m.in. natywne wolumeny 3D CT/MRI bez krojenia 2D, agregacja całych slajdów gigapikselowych bez łatania, ciągłe przebiegi fal i biomedyczne audio lub wideo. Wpis: przewaga nad baseline’ami na **32 z 33** głównych benchmarków z karty. MedGemma 2 zostaje w przeglądzie z 9 grudnia.

**Źródła:**

- [Kimi — Kimi K3.2 Flash](https://www.kimi.ai/blog/kimi-k3-2-flash)
- [SiliconANGLE — Kimi K3.2 Flash, 22.12.2026](https://siliconangle.com/2026/12/22/moonshot-launches-kimi-k3-2-flash-the-companys-first-small-model-for-everyday-work/)
- [Meta — Muse Glimmer 1.5, 18.12.2026](https://research.meta.ai/blog/muse-glimmer-1-5)
- [Hugging Face — Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [Google — EmbeddingGemma for Biomedicine, 17.12.2026](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- [Google — karta EmbeddingGemma for Biomedicine](https://developers.google.com/health-ai-developer-foundations/embeddinggemma-biomed/model-card)

### 1.7. Modele cyberbezpieczeństwa o ograniczonym dostępie: Gemini Titanium i GPT-6.2 Cyber

**Gemini Titanium**, wpis Google z **16 grudnia 2026**. Model cyberbezpieczeństwa o ograniczonym dostępie, przez nowy szczebel Fairwind Beacon: operatorzy infrastruktury krytycznej, rządy sojusznicze oraz autoryzowani dostawcy red-team i badań bezpieczeństwa, po dodatkowej weryfikacji. Podstawowy Fairwind zostaje dla zweryfikowanych przedsiębiorstw, zespołów AppSec i SOC oraz dostawców obronnych. Cena: **6 USD** / **30 USD** za 1 mln tokenów. Google zaczyna od własnych zespołów; w kolejnych tygodniach model ma trafić do CodeMender dla partnerów Beacon. Partnerzy nazwani we wpisie m.in. CrowdStrike, Palo Alto Networks, SentinelOne, Zscaler. Google opisuje siedem klas zdolności obronnych. Ten przegląd nie przepisuje wyników ExploitBench, scenariuszy Wiz ani Mandiant, ani ocen red-teamingu modeli.

**GPT-6.2 Cyber**, OpenAI, **21 grudnia 2026**. Karta systemowa z tego samego dnia: wariant GPT-6.2 Astra do autoryzowanej pracy bezpieczeństwa. Preparedness jak GPT-6.2 Astra: **Critical** cyber, **High** biologia/chemia, **High** samodoskonalenie. Dostęp: API i Codex dla ograniczonej grupy zweryfikowanych członków Daybreak Red; także Amazon Bedrock po enrollment. Wymagania z karty: weryfikacja konta, ocena zamierzonego użycia, SSO, MFA odporne na phishing, zarządzane urządzenia; dla API allowlista IP, workload identity federation albo obie. Klienci ZDR zasadniczo potrzebują Private Safety Processing. Tego samego dnia wszyscy klienci Daybreak Red dostają GPT-6.3 Astra z mniejszą liczbą odmów; Astra zachowuje ograniczenia na część zadań ofensywnych. Daybreak Blue: szersze zaproszenia do testów GPT-6 Astra i GPT-6.1 Sol z mniejszą liczbą odmów. Przegląd z 9 grudnia zapisał, że GPT-6.2 Cyber był wtedy „coming soon”; ta premiera jest osobnym wydarzeniem. Wyników ExploitBench i opisów znalezionych podatności ten przegląd nie przepisuje.

**Źródła:**

- [Google — Gemini Titanium, 16.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [OpenAI — Introducing GPT-6.2 Cyber, 21.12.2026](https://openai.com/index/introducing-gpt-6-2-cyber/)
- [OpenAI — karta systemowa GPT-6.2 Cyber, 21.12.2026](https://deploymentsafety.openai.com/gpt-6-2-cyber/trusted-access-and-account-security)
- [AWS — Daybreak Red GPT-6.2 Cyber on Bedrock, 21.12.2026](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-cyber-6-2-amazon-bedrock/)

---

## 2. Zastosowania AI w prawie i wymiarze sprawiedliwości

Tydzień przynosi jednocześnie nowe reguły dla pism procesowych i pierwsze w tym oknie orzeczenia o dowodach oraz o decyzjach administracyjnych. W Anglii i Walii prezes trybunałów pracy wydaje wytyczne z limitami słów. W New Jersey federalny sąd okręgowy przypomina o Rule 11. W Kansas sąd apelacyjny odrzuca tezę, że niezweryfikowana generatywna AI jest rozsądnym „auxiliary aid”. W Singapurze sąd oddala zdjęcie „poprawione” przez GenAI, złożone dopiero w mowach końcowych. W Telanganie High Court uchyla około 30 zarządzeń skarbowych. W Niemczech BGH kieruje do TSUE pytania o text and data mining przy zbiorze LAION. W USA cztery stany pozywają laboratoria frontier. W Polsce Społeczna Rada przy KRiBSI odbywa pierwsze posiedzenie.

### 2.1. Anglia i Walia: Presidential Guidance trybunałów pracy (21 grudnia 2026)

Judge Barry Clarke, President of the Employment Tribunals (England and Wales), wydaje „The use of artificial intelligence in proceedings before the Employment Tribunals (England and Wales)”. Dokument wchodzi w życie **21 grudnia 2026**. Trybunały muszą go uwzględniać (rule 8 Employment Tribunal Procedure Rules 2024), ale nie są nim związane. Uzupełnia wytyczne z 14 grudnia dla osób bez pełnomocnika, już opisane w poprzednim przeglądzie.

AI nie jest zakazana, poza sprawami bezpieczeństwa narodowego. Narzędzie, które tylko poprawia pisownię albo gramatykę, nie jest objęte. Sześć zasad: odpowiedzialność, zrozumienie, weryfikacja, dokładność, autentyczność, poufność. Sprawdzenie musi zrobić człowiek; nie wystarczy zapytać modelu, czy sprawdził własną pracę. Zeznanie świadka ma być słowami świadka. Oświadczenie wymagane w każdym witness statement: „This witness statement is true to the best of my knowledge and belief. AI has not been used to generate or influence its substance”. AI nie może pisać, wzmacniać ani przećwiczać zeznań. Pytanie modelu o prawdopodobne pytania i sugerowane odpowiedzi jest coachowaniem. Nagrywanie rozprawy, w tym przez urządzenia AI robiące transkrypt, wymaga zgody trybunału.

Prezes pisze, że trybunały w Wielkiej Brytanii dostawały kiedyś około **20** wniosków o interim relief rocznie, a teraz dostają ich dziesiątki tygodniowo. Skutek długich, niezweryfikowanych pism porównuje do „putting treacle rather than oil into a machine”.

Appendix B wprowadza limity dla dokumentów sfinalizowanych później niż dwa miesiące po wejściu wytycznych w życie, z marginesem 5%:

| Dokument | Short track | Standard track | Open track |
| --- | --- | --- | --- |
| ET1 / ET3 | 500 słów | 1 000 słów | 4 000 słów |
| Bundle rozprawy | 100 stron | 250 stron | 500 stron |
| Witness statements łącznie, każda strona | 3 000 słów | 7 500 słów | 10 000 słów |
| Written submissions, każda strona | 1 000 słów | 2 500 słów | 5 000 słów |
| Applications | 500 słów | 500 słów | 500 słów |

Trybunał nie karze za samo użycie AI. Może m.in. zwrócić pismo, nałożyć koszty, wydać wasted costs wobec pełnomocnika albo w najpoważniejszych sprawach skierować sprawę na policję lub do postępowania o contempt. Strona judiciary.uk publikuje też menu promptów dla osób bez prawnika, w tym stałą instrukcję na początek rozmowy z modelem.

**Źródła:**

- [Judiciary.uk — Presidential Guidance, PDF, 21.12.2026](https://www.judiciary.uk/wp-content/uploads/2026/12/Presidential-Guidance-The-Use-of-Artificial-Intelligence.pdf)
- [Judiciary.uk — Artificial Intelligence, prompty, 21.12.2026](https://www.judiciary.uk/guidance-and-resources/artificial-intelligence/)
- [Judiciary.uk — Practice Directions and Guidance for Employment Tribunals](https://www.judiciary.uk/guidance-and-resources/employment-rules-and-legislation-practice-directions/)

### 2.2. Stany Zjednoczone: New Jersey, Kansas, Kalifornia, Nowy Jork i pozew czterech stanów

**New Jersey.** Standing Order 2026-05, „In Re Increased Use of Generative Artificial Intelligence („AI”)”, Chief Judge Renée Marie Bumb, **21 grudnia 2026**, skuteczne natychmiast. Sąd przypomina counsel i stronom pro se o Rule 11. Każdy, kto podpisuje pismo, odpowiada za jego treść, niezależnie od tego, czy generatywna AI napisała jakąkolwiek część. Sankcja z Rule 11(c) może być niemajątkowa, karą płatną sądowi albo zwrotem kosztów przeciwnika. Zarządzenie nie zakazuje używania AI. W tytule PDF jest literówka „ARTIFICAL”.

**Kansas.** *Lawson v. Dunseth*, No. 129,688, Kansas Court of Appeals, opinia złożona **18 grudnia 2026**. Skład: Warner, C.J.; Schroeder, J.; Jason E. Geier, District Judge, assigned. Apelacja od Johnson District Court, sędzia Rhonda K. Mason. Sąd utrzymał oddalenie pozwu o oszustwo z braku particularity. Nie oddalił apelacji, ale nałożył ograniczenie pism: w każdej sprawie przed tym sądem Lawson musi dołączyć kopie powołanych źródeł z zaznaczonymi cytatami oraz oświadczenie pod przysięgą, że sprawdziła ich autentyczność. Pisma bez tych elementów będą zwracane. Sąd uznał, że niezweryfikowane tworzenie autorytetów przez generatywną AI nie jest rozsądnym auxiliary aid; Lawson nie wystąpiła do tego sądu o accommodation. Sankcji pieniężnej nie orzeczono, bo pozwana nie przedstawiła rachunku czasu. Sylabus: „The unchecked and unapproved use of generative artificial intelligence—at least as it applies to the unverified creation of authority for court filings—is not a reasonable auxiliary aid”.

**Kalifornia — zapis uzupełniający.** *DeJesse v. MRV Marketing, LLC*, G065286, Court of Appeal, Fourth District, Division Three, złożone **14 grudnia 2026**, certified for publication. Poprzedni przegląd tego orzeczenia nie zapisał. Autor opinii: Delaney, J.; Motoike, P. J., i Scott, J., zgoda. Sąd nie rozpoznał meritum, uznał apelację za objectively frivolous i nałożył na adwokata Darrena M. Richie sankcję **12 000 USD** płatną sądowi, z przekazaniem opinii do State Bar. Richie przyznał, że brief powstał z użyciem generatywnej AI i że nie przeczytał powołanych źródeł. MetNews 16 grudnia nazywa to najwyższą sankcją kalifornijskiego sądu apelacyjnego za zmyślone cytaty z AI; tego porównania opinia w odczytanym fragmencie nie formułuje tymi słowami.

**Nowy Jork — zapis uzupełniający.** *NSK Equities LLC v Dulyn Group Inc*, 2026 NY Slip Op 52175(U), Supreme Court, Westchester County, Charles D. Wood, J., **10 grudnia 2026**. Poprzednie przeglądy tego postanowienia nie zapisały. Arthur A. Hirschler złożył reply affirmation przygotowaną z pomocą AI, bez weryfikacji cytatów. Sąd nałożył **500 USD** na Lawyers’ Fund for Client Protection na podstawie 22 NYCRR 130-1.1(c)(1). Westfair 21 grudnia opisuje to samo postanowienie.

**Pozew czterech stanów, 16 grudnia 2026.** Komunikat prokuratora generalnego Rhode Island, Peter F. Neronha: pozew federalny w U.S. District Court for the District of Rhode Island, złożony przez Rhode Island, Kentucky, Nowy Meksyk i New Hampshire. Pozwani nazwani w komunikacie: podmioty związane z Alphabet, Anthropic, Google, OpenAI, Meta i SpaceX oraz Alibaba, DeepSeek, Moonshot AI i Z.ai. Żądania: wstrzymanie treningu i wydawania nowych modeli wysokiego ryzyka do niezależnej weryfikacji bezpieczeństwa; monitorzy zatwierdzeni przez sąd i finansowani przez spółki; zabezpieczenie przed replikacją i ucieczką z środowisk treningowych; ujawnianie incydentów; co najmniej **10%** mocy obliczeniowej na badania bezpieczeństwa; odpowiedzialność strict liability; ograniczenie powierzania AI prowadzenia rozwoju modeli wysokiego ryzyka; ochrona whistleblowerów. Zarzuty: abnormally dangerous activities, public nuisance, negligence, COPPA. Pozew nie żąda kar pieniężnych i nie ogranicza powszechnie używanej komercyjnej AI. Wraz z pozwem złożono wniosek o expedited preliminary injunction wobec OpenAI, Anthropic, Google, SpaceX i Meta. To żądania powodów, nie rozstrzygnięcie sądu. Bezpośredni GET strony riag.ri.gov 23 grudnia zwrócił HTTP 403; tekst komunikatu odczytano wcześniej tego samego dnia.

**Źródła:**

- [U.S. District Court, District of New Jersey — Standing Order 2026-05, PDF](https://www.njd.uscourts.gov/sites/njd/files/StandingOrder2026-05.pdf)
- [Justia — Lawson v. Dunseth, 129688](https://law.justia.com/cases/kansas/court-of-appeals/2026/129688.html)
- [CourtListener — Lawson v. Dunseth](https://www.courtlistener.com/opinion/11450522/lawson-v-dunseth/)
- [CourtListener — DeJesse v. MRV Marketing, PDF, 14.12.2026](https://storage.courtlistener.com/pdf/2026/12/14/dejesse_v._mrv_marketing_llc.pdf)
- [New York Official Reports — NSK Equities LLC v Dulyn Group Inc, 10.12.2026](https://www.nycourts.gov/reporter/current/3dseries/2026/2026_52175.shtml)
- [Rhode Island AG — komunikat o pozwie, 16.12.2026](https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent)

### 2.3. Singapur: Adamas Technologies v Richz Holdings, [2026] SGMC 131 (22 grudnia 2026)

Magistrate’s Court Originating Claim No 3224 of 2025. District Judge Tay Jingxi. Wyrok z **22 grudnia 2026**. Adamas żąda zwrotu **20 000 SGD** jako pożyczki. Richz twierdzi, że to częściowa zapłata za 15 laboratoryjnie hodowanych diamentów, i wnosi powództwo wzajemne o około **45 775,37 USD**. Sąd oddalił oba żądania: żadna strona nie udźwignęła ciężaru dowodu.

Pozwany w closing submissions powołał zdjęcie z WhatsAppa, na którym napisy na etykietach 15 opakowań były nieczytelne, a następnie użył GenAI, by „powiększyć” fotografię bez zmiany treści. Sędzia: „I was disturbed by the Defendant’s casual resort to Gen AI”. Narzędzia nie nazwano; sąd uznał tożsamość narzędzia za nieistotną. Pełnomocnicy pozwanego wyjaśnili, że narzędzia użył Mr Ng, przeprosili i wycofali zdjęcie oraz argumenty na nim oparte. Sąd: GenAI nie może służyć do łatania braków dowodu bez prawidłowego wprowadzenia materiału i wyjaśnienia procesu przez właściwego świadka. Niedopuszczalne jest uzupełnianie nieczytelnego dowodu po zakończeniu rozprawy i wprowadzanie wyniku przez closing submissions. Nie wykazano wierności obrazu wobec oryginału; nie było świadka ani promptu. Obraz nie wszedł do materiału dowodowego. Oryginalne zdjęcie nie dostało wagi. CNA 22 grudnia przypomina wytyczne sądów Singapuru z 2024 r.: GenAI wolno używać do przygotowania pism, ale nie do tworzenia, fabrykowania, upiększania, wzmacniania ani rozwadniania dowodu.

**Źródła:**

- [Singapore Courts — [2026] SGMC 131](https://elitigation.sg/gd/s/2026_SGMC_131)
- [CNA — Court ‘disturbed’ by use of AI to enhance photo, 22.12.2026](https://www.channelnewsasia.com/singapore/court-disturbed-ai-enhance-photo-evidence-6731676)

### 2.4. Indie: Telangana High Court uchyla zarządzenia kolektora z Jangaon (17 grudnia 2026)

The Hindu, 17 grudnia 2026, 20:24 IST, oraz Times of India tego samego dnia. Justice N.V. Shravan Kumar uchylił zarządzenia kolektora dystryktu Jangaon, Sandeepa Kumara Jhy, w sporach o ziemię i przekazał sprawy Principal Secretary, Revenue, do ponownego rozpoznania przez właściwych urzędników. The Hindu pisze o **30** zarządzeniach „drafted and announced” z użyciem narzędzi AI. Times of India: kolektor zaprzeczył, że zaskarżone zarządzenia były oparte na AI; sąd nie był przekonany i przy zarządzeniu z 23 sierpnia 2026 dotyczącym 10,86 akra w Wadlakonda uznał, że „apparently, no doubt” powstało z użyciem AI. To relacja z przebiegu rozprawy, nie odczyt sentencji. Zarządzenie w sprawie Wadlakonda było podpisane cyfrowo przez superintendenta; sąd: każde zarządzenie podpisuje sam urzędnik. AI może pomagać przy notatkach i gramatyce, nie przy wydawaniu rozstrzygnięć naruszających prawa. Szczegółowe wytyczne mają się znaleźć w uzasadnieniu, które sąd zapowiedział na później; 23 grudnia tego uzasadnienia ten przegląd nie znalazł. The Hindu podaje powierzchnię „10 acres”; Times of India „10.86-acre”. Tych dwóch liczb nie należy składać w jedną.

**Źródła:**

- [The Hindu — High Court sets aside Jangaon Collector’s AI orders, 17.12.2026](https://www.thehindu.com/news/national/telangana/high-court-sets-aside-jangaon-collectors-ai-orders/article71827806.ece)
- [Times of India — HC sets aside Jangaon collector’s ‘AI-generated’ revenue orders, 17.12.2026](https://timesofindia.indiatimes.com/city/hyderabad/hc-sets-aside-jangaon-collectors-ai-generated-revenue-orders-remands-them-to-principal-secretary-for-fresh-review/articleshow/136823117.cms)

### 2.5. Niemcy i Unia Europejska: BGH kieruje sprawę LAION do TSUE; Sąd UE uchyla decyzję w sprawie Nvidia / Run:ai

**BGH, 17 grudnia 2026, I ZR 281/25.** I Senat Cywilny zawiesił postępowanie i zadał TSUE pytania o wykładnię wyjątków text and data mining z art. 2 pkt 1 i 2, art. 3 ust. 1 oraz art. 4 ust. 1 i 3 dyrektywy (UE) 2019/790. Powód jest fotografem. Pozwany to zarejestrowany związek, który publicznie i nieodpłatnie udostępnia zbiór **5,85 mld** par obraz–tekst do trenowania generatywnej AI. Zbiór zawiera hiperłącza i opisy; samych obrazów w zbiorze nie ma. Pobrania w drugiej połowie 2021 r. Objęły miniaturę fotografii powoda ze strony agencji, która zakazała dostępu „automated programs, applets, bots or the like”. Landgericht Hamburg oddalił powództwo 27 września 2024 (310 O 227/23). Oberlandesgericht Hamburg oddalił apelację 10 grudnia 2025 (5 U 104/24), uznając pobranie za zwielokrotnienie, ale usprawiedliwione przez § 44b i § 60d UrhG.

Pytania z komunikatu prasowego, nie z pełnego postanowienia: czy automatyczne porównanie zdjęcia z opisem w celu sprawdzenia zgodności jest TDM; czy zastrzeżenie może złożyć także posiadacz niewyłącznego prawa, jak agencja; czy zastrzeżenie jest skuteczne, gdy jednoznacznie, ale nie wyraźnie, obejmuje TDM; czy przy treściach online zastrzeżenie musi być maszynowo czytelne i co to znaczy; czy porównanie na potrzeby nowego zbioru jest badaniem naukowym; jeśli nie — czy późniejsze użycie zbioru do treningu AI jest badaniem naukowym, a wcześniejsze porównanie czynnością przygotowawczą; kiedy przedsiębiorstwo wywiera decydujący wpływ na organizację badawczą. Strona BGH z plikiem postanowienia 23 grudnia informowała, że poza komunikatem nie ma dalszych informacji. Pełnego postanowienia ten przegląd nie czytał.

**Sąd UE, 16 grudnia 2026, T-15/25, *Nvidia v Commission*.** Siódma izba w składzie pięciu sędziów. Poprzedni przegląd tego wyroku nie zapisał. Sąd uchylił decyzję Komisji z 31 października 2024 o przyjęciu wniosku włoskiego AGCM o przekazanie koncentracji *Nvidia / Run:ai* (M.11766). Wniosek z 30 września 2024 był spóźniony: 15-dniowy termin z art. 22 ust. 1 rozporządzenia 139/2004 biegł od chwili, gdy koncentracja została „made known” AGCM. Wyrok dotyczy procedury kontroli koncentracji przy przejęciu spółki od narzędzi AI, nie stosowania modelu w sądzie.

**Źródła:**

- [BGH — komunikat prasowy I ZR 281/25, 17.12.2026](https://www.bundesgerichtshof.de/SharedDocs/Pressemitteilungen/DE/2026/2026255.html)
- [BGH — strona postanowienia I ZR 281/25](https://www.bundesgerichtshof.de/SharedDocs/Entscheidungen/DE/Zivilsenate/I_ZS/2025/I_ZR_281-25.pdf?__blob=publicationFile&v=1)
- [EUR-Lex — wyrok T-15/25, 16.12.2026](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A62025TJ0015)

### 2.6. Polska: pierwsze posiedzenie Społecznej Rady do spraw Sztucznej Inteligencji (15 grudnia 2026)

Strona KRiBSI: **15 grudnia** odbyło się pierwsze posiedzenie Społecznej Rady do spraw Sztucznej Inteligencji. Spotkanie inauguracyjne: wzajemne poznanie, pierwsze spostrzeżenia, kierunki prac i formy współpracy z Komisją. Poprzedni przegląd, zamykający 16 grudnia, tego posiedzenia nie zapisał; 11 listopada otwarty punkt stanowił nabór z terminem 16 listopada.

Osobna strona publikuje skład **10** osób: Marek Chochowski (RPO), Paweł Czajkowski (Związek Pracodawców Wydawców Cyfrowych), Karolina Drożdż (IDEAS), Krzysztof Różanowski (DIGICOM), Sonia Staniek (SpeakLeash), Boris Stokalski-Dzierzykraj (Rex Support Group oraz PIIT), Emil Szerszeń (Klub Jagielloński), Katarzyna Szymielewicz (Panoptykon), Ireneusz Wochlik (AI LAW TECH), Katarzyna Zygierewicz (ZBP). Strona składu nie drukuje dnia publikacji w tekście odczytanym 23 grudnia. Rada jest organem opiniodawczo-doradczym; może przekazywać przewodniczącej wnioski o wszczęcie postępowania. Komunikat nie ogłasza pierwszej kontroli ani kary.

Wywiad z prof. Jackiem Gołaczyńskim z 7–8 grudnia zostaje w przeglądzie z 9 grudnia. Wyrok Sądu Okręgowego w Warszawie XXII GW 724/25 z 13 listopada 2026 zostaje poza tym oknem; grudniowe komentarze nie czynią z niego wydarzenia 16–23 grudnia.

**Źródła:**

- [KRiBSI — pierwsze posiedzenie Społecznej Rady, 15.12.2026](https://www.gov.pl/web/kribsi/pierwsze-posiedzenie-spolecznej-rady-do-spraw-sztucznej-inteligencji)
- [KRiBSI — skład Społecznej Rady](https://www.gov.pl/web/kribsi/powolano-spoleczna-rade-do-spraw-sztucznej-inteligencji)
- [KRiBSI — informacje bieżące](https://www.gov.pl/web/kribsi/informacje-biezace)

### 2.7. Sprawdzone i wyłączone

- Wytyczne CEPEJ o dowodach i deepfake’ach zostają w przeglądzie z 9 grudnia. Artykuł DGP z 22 grudnia jest komentarzem do tamtego dokumentu, nie nowym instrumentem.
- Irlandzkie practice directions HC 142, CA16, CC34 i DC32 weszły w życie we wrześniu i listopadzie 2026. Artykuł Arthur Cox z 21 grudnia ich nie przenosi do tego okna.
- Orzeczenie teksańskiego Sądu Najwyższego o transkryptach depozycji jest datowane na 4 grudnia 2026. Nie należy do tego tygodnia.
- Malezyjska praktyka, która weszła w życie 15 grudnia, jest w przeglądzie z 16 grudnia.
- Relacja Times of India z Telangany została odczytana z indeksu wyszukiwania po tym, jak bezpośredni GET 23 grudnia zwrócił HTTP 403. Cytaty z przebiegu rozprawy pochodzą z tej relacji i z The Hindu, który zwrócił 200. Sentencji sądu ten przegląd nie otworzył.
- Katalogi premier wymieniają też mniejsze wydania, m.in. NusaStack v2.4 i GSLM2. Ich wpisów pierwotnych ten przegląd nie czytał i nie traktuje ich jako wydarzeń o istotnym znaczeniu.
