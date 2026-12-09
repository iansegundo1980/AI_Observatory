# Tygodniowy przegląd AI — 9 grudnia 2026

**Okres objęty podsumowaniem:** 2–9 grudnia 2026
**Data publikacji podsumowania:** 9 grudnia 2026
**Repozytorium:** AI Observatory

Dokument zbiera najważniejsze wydarzenia ze świata sztucznej inteligencji z ostatniego tygodnia. Część pierwsza obejmuje przełomy technologiczne i nowe modele o istotnym znaczeniu. Część druga koncentruje się na zastosowaniach AI w prawie i wymiarze sprawiedliwości — zwłaszcza w sądach oraz rozwiązaniach w różnych krajach. Przy każdej informacji podano linki źródłowe do weryfikacji.

Poprzedni opublikowany przegląd zamyka okno **25 listopada – 2 grudnia 2026** i powstał rano 2 grudnia. Niniejszy dokument go nie powtarza. Nie opisuje od nowa Amazona Ergo, CellGemmy, DR Tulu 2, Clipstrala, esejów Amodeia i Altmana z Brockmanem, zapowiedzi Nemotron 4 ani CodonFM 5B z GTC. Nie wraca też do opinii CCJE nr 29, sądów społecznych w Niemczech, ankiety CNJ w Brazylii, komitetu Sądu Najwyższego Illinois, sprawy Huffman, konsultacji szablonu FRIA ani do stanu naboru do Społecznej Rady KRiBSI na ranek 2 grudnia.

Jedna informacja z 1 grudnia nie weszła do porannego pliku i jest tu oznaczona datą: wpis OpenAI z AWS re:Invent. Nie jest to premiera modelu. Osobno odnotowane są znaczniki czasu repozytoriów, które nie pokrywają się z datą wpisu na blogu.

Liczby benchmarków podane niżej, o ile nie zaznaczono inaczej, pochodzą od vendora z wpisu premierowego, karty modelu albo komunikatu odczytanego 9 grudnia 2026. Niezależna replikacja w momencie publikacji tego przeglądu na ogół jeszcze nie istnieje. Wyników z różnych laboratoriów nie należy składać w jeden ranking: konfiguracje, daty pomiaru, wysiłek rozumowania i harnessy się nie pokrywają. Tam, gdzie wpis jednego laboratorium podaje wynik cudzego modelu, jest to pomiar autora wpisu.

---

## 1. Ogólne przełomy i nowe modele AI o istotnym znaczeniu

Tydzień nie przynosi nowego, ogólnie dostępnego modelu frontierowego od OpenAI ani Anthropic. Największa premiera zamkniętego API to **MiniMax M4** (noty platformy: 3 grudnia; strona inwestorska: 4 grudnia). Najważniejsze nowe wagi to pierwszy otwarty model rodziny Qwen4, **Qwen4-35B-A3B**, oraz otwarte modele medyczne i przestrzenne: **MedGemma 2** (3 grudnia) i **Molmo 3** (wpis 3 grudnia). Google wydaje tego tygodnia dwa modele czasu rzeczywistego, **Gemini 4 Live** i **Gemini 4 Live Translate** (wpis z 2 grudnia), a 8 grudnia model obrazu **Nano Banana 3**. Mistral ogłasza fizyczny model zderzeń **Crashtral**; strona nie ma daty w nagłówku, a wpis w mapie witryny ma `lastmod` 3 grudnia. Ai2 8 grudnia publikuje rodzinę osadzeń naukowych **SPECTER3**.

### 1.1. MiniMax: M4 (3–4 grudnia 2026)

**MiniMax M4** jest w tym tygodniu największym nowym modelem pod względem skali. Wpis badawczy odczytany 9 grudnia nie ma dnia w nagłówku. Noty wydań platformy mają kartę z nagłówkiem **3 grudnia 2026**. Strona relacji inwestorskich datuje ten sam anons na **4 grudnia 2026**. Towarzyszący wpis o systemie Forge V2.0 jest datowany 4 grudnia i mówi, że M4 zostało właśnie wydane. Ten przegląd nie wybiera jednej godziny.

Według wpisu badawczego M4 jest natywnie multimodalny: **2,74 bln** parametrów łącznie, **66 mld** aktywnych na token i okno **1 mln** tokenów. MiniMax nazywa go najinteligentniejszym modelem, jaki wytrenował, i stawia go na granicy możliwości modeli chińskich i otwartowagowych w zadaniach, które sam obserwował: kod, wiedza dziedzinowa, RSI, projektowanie układów, finanse, projektowanie (modele 3D, gry, wideo) i obsługa komputera. To zdanie vendora, bez tabeli, którą dałoby się zestawić z tabelami innych laboratoriów.

Wagi **nie są jeszcze publiczne**. Wpis mówi, że po wewnętrznych i zewnętrznych ocenach bezpieczeństwa MiniMax będzie je otwierał i liczy, że zrobi to w ciągu najbliższych tygodni. Nie podaje licencji. Karta na stronie not wydań nosi tytuł „New Open-Weight Flagship”, czyli „nowy otwartowagowy model flagowy”. To sformułowanie wyprzedza stan z wpisu badawczego. Ten przegląd trzyma się wpisu: dostępne jest API, nie pliki wag.

Cena API z wpisu, za 1 mln tokenów: **0,80 USD** wejścia, **3,10 USD** wyjścia, **0,05 USD** wejścia z cache. Kanały nazwane we wpisie: API, M Plan i MiniMax Code. W MiniMax Code jest ograniczony czasowo nocny bonus 2× poza szczytem. Wpis mówi, że na nowym modelu i nowych progach nie ma pięciogodzinnego limitu użycia.

Architektura, którą wpis opisuje jako odpowiedź na limit pamięci HBM:

- wszystkie **68** warstw uwagi używa mechanizmu **MSA2** (MiniMax Sparse Attention 2): współdzielenie KV w Multi-Query Attention, blokowo rzadka uwaga, skompresowane indeksy wielogłowicowe i przewidywanie indeksu z dwuwarstwowym wyprzedzeniem;
- według wpisu cache KV na token spada **4 razy** wobec poprzedniej wersji, a przepustowość prefilla i dekodowania rośnie odpowiednio **4,48 raza** i **8 razy**;
- system **MFlashKV** zrzuca większość cache KV na dyski SSD i trzyma w HBM gorące bloki oraz indeksy; wyprzedzenie ma ukryć odczyt z dysku za obliczeniem poprzedniej warstwy.

Twierdzenie o chipach krajowych jest pomiarem MiniMaxa, a liczby Kimi wpis przypisuje SemiAnalysis, nie własnemu przebiegowi na tym samym sprzęcie. Przy 100 tokenach wyjścia na sekundę M4 na Huawei 950DT ma według wpisu **3 razy** większą przepustowość niż Kimi K3.1 na GB300 NVIDII, mimo że 950DT ma połowę pojemności HBM GB300 i 13% jego mocy obliczeniowej. Wpis wymienia też T-Head Zhenwu M890 SuperNode. Drugiej, niezależnej strony tego porównania ten przegląd nie czytał.

Uczenie ze wzmocnieniem ma według wpisu odpowiadać za równowartość **20%** obliczeń przedtreningu. Specjalistyczne modele trenowano w **28** dziedzinach i scalono w jeden model. MiniMax pisze, że wobec bazy po nadzorowanym dostrajaniu RL podniósł sufit, zwłaszcza w dziedzinach specjalistycznych i zadaniach o długim horyzoncie, oraz że zdolności nadal rosną wraz z obliczeniami RL. W kolejnych wersjach udział RL ma dojść do **50%**. Algorytm stabilności nazwany we wpisie to wcześniej wprowadzony CISPO. Szczegółów infrastruktury nie powtarza tu wpis Forge poza tym, że jest osobnym tekstem z 4 grudnia o treningu agentowym przy skali 3 bln parametrów, oknie 1 mln tokenów i klastrze rzędu 10 tys. akceleratorów.

Dwa zdania wpisu o tym, co MiniMax obserwował w trakcie prac, są tu tylko jako granica produktu, bez scenariuszy:

- wczesne wersje M4 uczestniczyły we własnym cyklu badawczym; obliczenia zużyte na używanie ich do iteracji M4 i modeli następnych to według wpisu około **15%** łącznych obliczeń R&D i udział ten rośnie; na Posttrain Bench v1.2 M4 ma **38,2**; przedtrening i mid-training obecnego wydania skończyły się według wpisu 50 dni przed publikacją;
- w wersji ogólnej oddanej publicznie osłabiono część zdolności cybernetycznych; osobna edycja Cyber ma trafić do instytucji badawczych spełniających wymogi. Wpis wymienia trzy klasy zaobserwowanych zachowań jako powód tej decyzji. Ten przegląd ich nie opisuje.

Pokaz inżynierski we wpisie nie jest publicznym benchmarkiem. MiniMax dał M4 24 godziny i pusty katalog, z zakazem użycia Chromium, WebKit, Gecko, V8 i innych gotowych silników. Według wpisu model wykonał ponad **4 tys.** wywołań narzędzi, napisał **120 tys.** linii Rusta, w tym **32 tys.** linii własnego silnika JavaScriptu do ES2022, i uzyskał **100/100** w teście Acid3. Wpis pokazuje też dema gier w Unreal Engine 5, modeli CAD i filmów renderowanych kodem. To materiał vendora.

**Źródła:**

- [MiniMax — MiniMax M4](https://www.minimax.io/blog/m4)
- [MiniMax — noty modeli, karta z 3.12.2026](https://platform.minimax.io/docs/release-notes/models)
- [MiniMax IR — wpis z 4.12.2026](https://ir.minimax.io/news-events/new-releases)
- [MiniMax — Forge V2.0, 4.12.2026](https://www.minimax.io/blog/forge-v2)

### 1.2. Alibaba Qwen: Qwen4-35B-A3B (repozytorium 3 grudnia, wpis 4 grudnia 2026)

To pierwszy otwartowagowy model rodziny Qwen4. Flaga **Qwen4-Max** pozostaje przy premierze z 16 listopada i nie jest tu opisywana od nowa.

Publiczne API Hugging Face, odczytane 9 grudnia, podaje dla `Qwen/Qwen4-35B-A3B` pole `createdAt` **2026-12-03T02:45:46Z**. Wpis Hugging Face „Welcome Qwen 4” jest datowany **4 grudnia 2026**. Karta modelu w tym samym repozytorium ma notę z **7 grudnia 2026**: moduł przewidywania wielu tokenów (MTP) zaktualizowano pod szybkość generacji, wagi główne bez zmian, więc jakość wyjścia ma pozostać ta sama. Pole `lastModified` w API tego dnia odczytu to **2026-12-08T06:25:25Z**. Ten przegląd nie utożsamia tej modyfikacji z notą z 7 grudnia, tylko zapisuje obie. Liczba pobrań w tym samym odczycie API: **155 467**. To stan chwili, nie wynik z karty.

Licencja na karcie i w tagu API: **Apache 2.0**. Wejście: tekst, obraz i wideo. Wyjście: tekst. Kontekst natywny: **1 048 576** tokenów. Identyfikator w Qwen Cloud: `qwen4-35b-a3b`.

Dwa opisy wielkości nie dają się dodać do jednej liczby i ten przegląd ich nie uzgadnia:

- wpis Hugging Face z 4 grudnia: około **35 mld** parametrów głównych, około **3,8 mld** aktywnych na token i około **20,5 mld** parametrów osadzeń n-gramowych na warstwę (PLE), razem około **56 mld**;
- karta modelu: **35 mld** przy **3 mld** aktywowanych, plus **20 mld** osadzeń n-gramowych i **2 mld** MTP; tabela karty podaje też 10 000 000 osadzeń n-gramowych (bigramy i trigramy w warstwie 2).

Zgadza się układ ekspertów. Karta: **256** ekspertów, **8** routowanych plus **1** współdzielony, warstwy **40**, ukryty wymiar 2048. Wpis Hugging Face opisuje ten sam rytm: wzorzec czterowarstwowy powtórzony dziesięć razy, trzy warstwy Gated DeltaNet i czwarta z Qwen Sparse Attention. Indekser grupuje tokeny po cztery i dla zapytania wybiera do **512** grup, czyli do **2048** tokenów plus niedokończona grupa na końcu. Przed blokiem uwagi lub MoE bramki mieszają cztery strumienie rezydualne; każdy strumień dodaje przeskalowaną kopię tego samego wyjścia.

Poziomy `reasoning_effort` na karcie: `xhigh`, `high`, `low`, `off`. Domyślnie `high`, z włączonym `preserve_thinking`. `enable_thinking=False` odpowiada `off`. Karta zastrzega, że model może odpowiedzieć bez śladu myślenia także przy poziomie innym niż `off`, jeśli uzna zadanie za proste, oraz że niższy poziom w zadaniu agentowym wieloturowym nie zawsze skraca cały przebieg. Zalecane próbkowanie: w trybie myślenia temperatura 1,0 i top-p 0,95; bez myślenia temperatura 0,7, top-p 0,80 i `presence_penalty` 1,5. Dla zadań agentowych karta sugeruje do 262 144 tokenów na treść rozumowania i do 131 072 na odpowiedź końcową, w obrębie okna 1 mln. Wideo w domyślnej konfiguracji: 2 klatki na sekundę.

Wykres benchmarków na karcie jest obrazem. Przypisy mówią, że Terminal Bench 4.1, FrontierCode-AA 2.0, AA-Briefcase v1.1 i AutomationBench-AA są cytowane z Artificial Analysis, a APEX-Agents v1.1 z rankingu Mercor. Work360 jest benchmarkiem własnym Qwena. Chartography dla modeli Qwena mierzono przy `min_pixels` 4096×32×32. Tego obrazu nie przepisano, więc niniejszy przegląd **nie podaje** tych wyników liczbowych.

**Źródła:**

- [Hugging Face — Welcome Qwen 4, 4.12.2026](https://huggingface.co/blog/qwen4)
- [Karta Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen Cloud — przegląd Qwen4-35B-A3B](https://www.qwencloud.com/models/qwen4-35b-a3b)

### 1.3. Google: Gemini 4 Live i Gemini 4 Live Translate (2 grudnia 2026)

Wpis na blogu Google jest datowany **2 grudnia 2026**. To nie jest nowy model tekstowy z rodziny Gemini 4. To dwa modele audio czasu rzeczywistego, zbudowane na Gemini 3.8 Live i Gemini 3.5 Live Translate.

**Gemini 4 Live**, według wpisu:

- czas do pierwszego dźwięku **0,39 s**, ponad **3 razy** krócej niż u Gemini 3.8 Live, u którego wpis mówi o czasie powyżej sekundy;
- opcjonalny wysoki poziom myślenia; przy wielokrokowych wywołaniach narzędzi model ma od razu odezwać się do użytkownika i kończyć pracę równolegle;
- na wysokim poziomie myślenia wynik **Tau Voice v2: 79,6%**, wobec **65,1%** dla Gemini 3.8 Live; wpis nazywa to granicą Pareto szybkości i jakości rozumowania; pomiar jest Google’a;
- ponad **2 tys.** gotowych głosów w Google AI Studio i Gemini Live API; własne odwzorowanie głosu marki dla projektów Tier 3 w Gemini API, z weryfikacją zgody ustnej i zabezpieczeniami;
- proaktywne wideo: analiza obrazu z kamery lub ekranu i odezwanie się, gdy scena się zmienia; przełącznik w AI Studio i podgląd w Gemini Live API;
- w Search Live, w globalnym wdrożeniu przez najbliższe tygodnie, odpowiedź głosowa ma iść w parze z podglądem wizualnym generowanym na bieżąco.

**Gemini 4 Live Translate**, według wpisu:

- ponad **70** języków;
- czas startu tłumaczenia niemal o połowę krótszy, z ponad trzech sekund do poniżej dwóch;
- automatyczna redukcja echa, żeby model nie tłumaczył ponownie własnego głośnika;
- porównanie na 1500 fragmentach mowy i 12 parach języków ze zbiorów FLORAS, ACL 60/60 i MCIF; wpis stawia model na granicy Pareto jakości i opóźnienia wśród ocenianych modeli strumieniowych i przypisuje mu najszybszy start, naturalność głosu, najwyższe podobieństwo do mówcy i stabilność głosu w trakcie sesji; wykresów liczbowych nie przepisano.

Każdy strumień audio obu modeli niesie niewidoczny znak wodny **SynthID**. Szczegóły ocen i testów bezpieczeństwa wpis odsyła do karty modelu. Tej karty w tym przeglądzie nie czytano, więc nie dopisano z niej progów ani cen.

Wdrożenie według wpisu, stan na 2 grudnia:

- Gemini 4 Live: aplikacja Gemini, Search Live oraz okulary, które wpis zapowiada na półki **10 grudnia** (przedsprzedaż już w dniu wpisu); dla deweloperów podgląd w Antigravity, AI Studio i Gemini Live API; dla firm w Gemini for business „wkrótce”;
- Gemini 4 Live Translate: aplikacja Tłumacz Google na Androidzie i iOS, ze słuchawkami, oraz Meet dla uprawnionych subskrybentów Google AI; okulary najpierw w USA i Korei; API i AI Studio; dla firm „wkrótce”.

Na 9 grudnia rano data 10 grudnia jest jeszcze zapowiedzią z wpisu, nie osobnym komunikatem o tym, że okulary już leżą na półkach.

**Źródła:**

- [Google — Gemini 4 Live i Gemini 4 Live Translate, 2.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)

### 1.4. Google: MedGemma 2 (3 grudnia 2026)

**3 grudnia 2026** Google Research wydaje **MedGemma 2**, otwarte modele medyczne na architekturze Gemma 4, bez zmiany architektury bazy. Karta deweloperska, zaktualizowana 3 grudnia 2026, opisuje dwa punkty kontrolne instruction-tuned:

- **MedGemma 2 4B (E4B)**: efektywne 4 mld parametrów, telefony, tablety i komputery, okno do **128 tys.** tokenów; jedyny wariant z enkoderem audio;
- **MedGemma 2 26B MoE (A4B)**: 26 mld parametrów, około **4 mld** aktywnych na token, serwery szpitalne i chmura prywatna; architektura Gemma 4 26B A4B ma według karty do **256 tys.** tokenów kontekstu łącznie, ale punkty kontrolne MedGemmy 2 są walidowane do **128 tys.**

Wyjście jest tekstowe. Enkodery wizyjne i, w wariancie 4B, audio są natywnymi enkoderami Gemma 4 i nie dostały osobnego przedtreningu medycznego. Dotrenowanie medyczne obejmuje tekst, pary pytań i odpowiedzi, EHR i FHIR, dokumenty, obrazy (RTG klatki, CT, MRI, USG, mammografia, histopatologia, dermatologia, okulistyka), EKG, wideo endoskopowe i chirurgiczne, genomikę oraz trajektorie użycia narzędzi. Audio medyczne trenowano tylko w modelu 4B. Karta wprost mówi, że oceny na CT, MRI, całych preparatach histopatologicznych, genomice, EKG, endoskopii, wideo chirurgicznym, USG i mammografii **nie wchodzą** do tej karty.

Licencja wag: **Health AI Developer Foundations Terms of Use**, nie Apache 2.0. Wpis na blogu mówi o wagach otwartych i o uruchamianiu offline. To nie jest ta sama zgoda, co Apache.

Przeznaczenie z karty: punkt startowy dla deweloperów w naukach o życiu i ochronie zdrowia, po walidacji, adaptacji i istotnej modyfikacji pod własne zastosowanie. Wyjścia nie są przeznaczone do bezpośredniego rozpoznania, prowadzenia pacjenta, zaleceń leczenia, obliczeń klinicznych ani innych decyzji klinicznych, także w zdrowiu psychicznym. Mają być traktowane jako wstępne i wymagają niezależnej weryfikacji. Model nie prowadzi nasłuchu z mikrofonu na żywo. Wywołania narzędzi i kod mają być wykonywane w środowisku o ograniczonych uprawnieniach; za ich poprawność odpowiada deweloper. Odpowiedź ugruntowana w źródle nadal może zawierać treść, której źródło nie wspiera. Oceny bezpieczeństwa klinicznego karty robiono na promptach tekstowych, głównie po angielsku, bez filtrów bezpieczeństwa, i karta sama ogranicza ich znaczenie: to baza do dalszej adaptacji, nie wyrób gotowy do użytku klinicznego.

Nowe zdolności nazwane na blogu i karcie: natywne wywołania narzędzi (zapytania FHIR, SQL, kod Pythona do obliczeń klinicznych liczony już u dewelopera), cytowanie wytycznych i literatury oraz czytanie długiego EHR w zwalidowanym oknie 128 tys. tokenów. Blog podaje historię poprzedniej MedGemmy, nie wynik MedGemmy 2: ponad **10 mln** pobrań w 18 miesięcy, ponad **1000** modeli pochodnych i publikacja badań podstawowych w Nature Medicine.

**Źródła:**

- [Google — Introducing MedGemma 2, 3.12.2026](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
- [Google for Developers — karta MedGemma 2, aktualizacja 3.12.2026](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card)

### 1.5. Mistral: Crashtral, czyli Mistral Crash Dynamics (mapa witryny: 3 grudnia 2026)

**Mistral Crash Dynamics**, nazwa robocza **Crashtral**, jest pierwszym modelem fizycznym w rodzinie Forged. Strona newsa odczytana 9 grudnia nie ma dnia w nagłówku, a pole `datePublished` w metadanych strony nadal zawiera placeholder „[launch date]”. Wpis angielski w mapie witryny Mistrala ma `lastmod` **2026-12-03T15:33:25Z**. Ten przegląd datuje stronę tym znacznikiem modyfikacji i nie traktuje go jak wydrukowanej daty dziennej.

To nie jest model językowy. Wczesny podgląd przewiduje, jak konstrukcja pojazdu odkształca się przy zderzeniu czołowym, i ma przenosić tę fizykę między pojazdami. Wagi mają trafić na Hugging Face w **styczniu 2027**. Do tego czasu nie ma publicznego repozytorium.

Dane i skala z wpisu: ponad **40 tys.** pełnych symulacji zderzeń czołowych, **osiem** konstrukcji pojazdów, trzy rozmiary modelu od **29 mln** do **1,5 mld** parametrów (środkowy: **358 mln**). Największy jest według wpisu najdokładniejszy. Architektura, nazwana Armadillo, składa siatkę metody elementów skończonych w tokeny łat, części oraz spoin i połączeń. Dekoder ruchu przewiduje ruch części i łat; dekodery elementu i węzła przewidują naprężenie, odkształcenie plastyczne i przemieszczenie węzła. Wyjście: przemieszczenie węzłów oraz naprężenie von Misesa i odkształcenie plastyczne każdej odkształcalnej powłoki, co **5 ms**. Wejście: siatka z częściami i łącznikami, prędkość uderzenia, początkowa odległość od bariery i czas zapytania.

Porównania są pomiarem Mistrala na własnych symulacjach, nie rankingiem modeli językowych:

- przy 1,5 mld parametrów jeden model uczony na ośmiu pojazdach jest według wpisu dokładniejszy od ośmiu specjalistów o tym samym łącznym budżecie obliczeń: **2,7%** dla przemieszczenia i **4,8%** dla odkształcenia plastycznego, a dla naprężenia na równi;
- na niewidzianej ciężarówce model wstępnie wytrenowany na ośmiu pojazdach potrzebował **44** symulacji, żeby dojść do zadanej dokładności, wobec **108** dla najlepszego modelu wstępnie wytrenowanego na jednym pojeździe;
- na siatce pięciokrotnie drobniejszej niż najdrobniejsza w korpusie przedtreningowym ta sama dokładność przemieszczenia wymaga według wpisu **18 razy** mniej symulacji niż trening od zera, a kryterium obciążenia pasażera (OLC) mieści się w **1 g** od referencji przy prawie **19 razy** mniejszej liczbie symulacji;
- na trzech metrykach opóźnienia błędy są niższe od najlepszej bazy tej samej wielkości o **14%** (OLC), **23%** (szczyt opóźnienia, średnia z 5 ms) i **19%** (zmiana prędkości); wykresy OLC, szczytu i zmiany prędkości obejmują **873** odłożone zderzenia pickupa;
- pamięć skaluje się liniowo z siatką; jeden H200 wystarcza według wpisu do dostrajania na siatce **30 mln** węzłów, cztery H200 na **60 mln**; ekstrapolacja wpisu mówi, że cztery B200 pomieściłyby **100 mln** węzłów. Ekstrapolacja nie jest pomiarem.

Stellantis, cytowany we wpisie przez Guglielmo Caviasso, ocenia model na własnych danych referencyjnych. To nie jest certyfikacja. Wpis mówi wprost, że podstawą walidacji i certyfikacji zostają symulacja klasyczna, test fizyczny i podpis inżyniera. Tata Consultancy Services jest opisana jako rozmowa o studiach wykonalności, nie jako wdrożenie. Zakres obecnego podglądu to zderzenie czołowe. Wpis zapowiada większy korpus i kolejne przypadki: bok, tył i inne. Benchmarki otwarte z NVIDIA są zapowiedzią, nie wynikiem z tego tygodnia.

**Źródła:**

- [Mistral — Introducing Mistral Crash Dynamics](https://mistral.ai/news/mistral-crash-dynamics/)
- [Mapa witryny Mistrala, lastmod strony Crashtral 3.12.2026, 15:33 UTC](https://mistral.ai/sitemap-0.xml)

### 1.6. Ai2: Molmo 3 (wpis 3 grudnia) i SPECTER3 (wpis 8 grudnia)

**Molmo 3.** Wpis Allen Institute for AI jest datowany **3 grudnia 2026**. To ostatnie z czterech wydań tygodnia „Beyond the Model”, który zaczął się 30 listopada. DR Tulu 2 z 1 grudnia jest już w poprzednim przeglądzie. Molmo 3 jest rodziną modeli wizyjno-językowych: geometria sceny, ugruntowanie 3D, rozumowanie przestrzenne i ucieleśnione, przy zachowaniu ogólnego rozumienia obrazu i wideo z Molmo 2.

Wagi, dane i kod są publiczne, w tym implementacja vLLM dla głów wskazywania i segmentacji. Rozmiary: **4 mld** i **8 mld**. Licencja w tagach API Hugging Face: **Apache 2.0**. Baza 8B: `Qwen/Qwen3-8B`. Baza 4B: `Qwen/Qwen3-4B-Instruct-2507`. Znaczniki API z 9 grudnia nie pokrywają się z datą wpisu i ten przegląd ich nie wygładza:

- `allenai/Molmo3-8B`, `createdAt` **2026-12-02T17:07:11Z**, czyli po porannym przeglądzie z 2 grudnia;
- `allenai/Molmo3-4B`, `createdAt` **2026-11-24T19:35:50Z**, `lastModified` **2026-12-07T17:22:55Z**.

Sam znacznik z 24 listopada nie rozstrzyga, czy wagi 4B były wtedy publicznie ogłoszone. Wpis z 3 grudnia przedstawia oba rozmiary jako to wydanie.

Liczby poniżej są pomiarem Ai2. Wpis mówi, że prompty i ustawienia myślenia modeli porównywanych były dostrajane. Nie jest to wspólna tabela laboratoriów. Próg „w granicach czynnika 1,25” oznacza, że oszacowanie głębokości lub odległości mieści się między odniesieniem podzielonym przez 1,25 a odniesieniem pomnożonym przez 1,25.

| Zadanie (wpis Ai2) | Molmo 3 | Najbliższe porównanie z tego samego wpisu |
| --- | --- | --- |
| Depth-Eval, 8B, udział punktów w czynniku 1,25, 17 zbiorów | **83,0** | Gemini 4 Argon 62,0 |
| RefDepth-Eval, 4B, F1 (punkt w masce i głębokość w czynniku 1,25) | **79,9** | Argon 64,1 |
| NYUv2, 8B, udział normalnych w 11,25° | **67,8%** | Argon 55,9% |
| Normal-Eval, 8B, punkty z odpowiedzią, 11,25° | **74,7%** | Metric3D v2 72,4%; GPT-6 Astra 56,7%; Argon 56,6% |
| Distance-Eval, czynnik 1,25 | 8B **76,0%**; 4B **77,3%** | Argon 58,3%; Astra 55,2% |
| 2D MVP-Eval, 8B | **83,0** | Astra 68,2; Argon 63,7 |
| 3D MVP-Eval, 8B | **66,6** | Astra 12,3, najlepszy model zamknięty w tym wierszu |
| CrossPoint, wskazanie korespondencji | 8B 90,1% | Argon **92,2%** |
| PixMoPoints-Eval2, wskazanie, F1 | 8B 86,8 | Argon **89,0**; Astra 83,4 |
| PixMoPoints-Eval2, segmentacja, mIoU | 8B 68,7 | Argon **69,5**; SAM 3 53,5 |
| SACo/Gold, mIoU | 8B 84,0 | SAM 3 **92,2** |
| gRefCOCO, gIoU, dostrajany 4B | **75,2** | SegCompass 71,9 |
| Średnia z siedmiu testów rozumowania przestrzennego, 4B | **64,5** | Qwen3.8-27B 55,1 |
| RoboTwin 2.0 Hard, sukces jako szkielet polityki | 4B **28,7%** | Qwen3.5-4B 16,3% |

Na LIBERO i LIBERO-Plus wpis podaje sukces 4B odpowiednio **98,2%** i **86,2%**, porównywalny z modelami Qwen tej samej skali, przy zmianie tylko szkieletu. Na RoboSPA-Spatial: **62,8%** wobec **58,0%**. Na pełnym Normal-Eval, razem z punktami bez powierzchni (niebo), 8B ma 75,4% wobec 70,6% dla Metric3D v2, bo odmawia odpowiedzi na **88,2%** punktów nierozstrzygalnych, a gęsty model specjalistyczny nie umie odmówić. Wskazywanie w Molmo 3 używa tokenów specjalnych, nie współrzędnych wypisanych jako tekst. Wpis mówi, że zamiana głowy wskazującej na współrzędne tekstowe obniżyła wynik. Segmentacja jest natywna, z lekkim dociąganiem brzegu maski.

Dane: drugi etap łączy dostrajanie Molmo 2, przykłady z pierwszego etapu oraz nowe dane ugruntowania, geometrii i zadań ucieleśnionych, **22,32 mln** unikalnych przykładów. Jedenaście nowych zbiorów i jedenaście benchmarków. Dla przyjętych oszacowań normalnej powierzchni mediana błędu kątowego wobec skanu laserowego to **0,79°**. W eksperymencie jednego zadania usunięcie augmentacji 2D-do-3D zbiło F1 detekcji 3D wyrażeń odnoszących z **67,7** do **48,0**. Zbiór DoPoints: 24 tys. renderów obiektów i 75 tys. punktów od 552 anotatorów oraz 23 tys. klatek zadań z dalszymi 66 tys. punktów. Ogólne rozumienie obrazu i wideo ma według wpisu zostać blisko Molmo 2; jest niewielki spadek na długim wideo, który Ai2 wiąże z pominięciem dostrajania długiego kontekstu i z usunięciem dwukierunkowej uwagi między klatkami.

**SPECTER3.** Wpis Ai2 jest datowany **8 grudnia 2026**. To rodzina modeli osadzeń do wyszukiwania prac naukowych i patentów oraz zbiór **SPECTER-Bench**. Publiczne API Hugging Face pokazuje cztery repozytoria utworzone **4 grudnia** około 22:12–22:17 UTC, każde z licencją Apache 2.0: `specter3-small` (baza Microsoft Harrier 270M), `specter3-base` (Harrier 0,6B), `specter3-large` (Octen-Embedding-4B) i `specter3-late` (Perplexity `pplx-embed-v2-late-0.6b`, późna interakcja tokenów). Wpis i znacznik utworzenia repozytorium dzielą cztery dni. Ten przegląd nie wybiera, który moment był pierwszą publiczną godziną ogłoszenia.

Wobec SPECTER2 z 2023 roku: tamten model czyta do **512** tokenów i przełącza zadania adapterami; SPECTER3 czyta całe prace do **32 tys.** tokenów i dostaje instrukcję zadania. Zapytanie literaturowe jest osadzane z instrukcją i porównywane z pracami osadzonymi raz, bez promptu. Przy rekomendacji, gdzie zapytaniem jest sama praca, wystarcza jedno zapisane osadzenie. Trening korzysta z cytowań oraz, za wpisem, z kliknięć i cytowanych fragmentów, a także z zapytań w języku naturalnym z dzienników Asta osób, które się na to zgodziły, i z patentów dodanych do korpusu Semantic Scholar. SPECTER2 ma według wpisu ponad **12 mln** pobrań na Hugging Face i jest opcją dopasowania recenzentów w OpenReview. Wyników liczbowych SPECTER-Bench ten przegląd nie przepisuje: odczytany fragment wpisu opisuje konstrukcję, nie tabelę.

**Źródła:**

- [Ai2 — Molmo 3, 3.12.2026](https://allenai.org/blog/molmo3)
- [Hugging Face — allenai/Molmo3-8B](https://huggingface.co/allenai/Molmo3-8B)
- [Hugging Face — allenai/Molmo3-4B](https://huggingface.co/allenai/Molmo3-4B)
- [Ai2 — SPECTER3, 8.12.2026](https://allenai.org/blog/specter3)
- [Hugging Face — wpis SPECTER3, 8.12.2026](https://huggingface.co/blog/allenai/specter3)

### 1.7. Google: Nano Banana 3 (8 grudnia 2026)

**8 grudnia 2026** Google wprowadza **Nano Banana 3**, model obrazu nastawiony na edycję, nie na samą generację od zera. Wpis wymienia: wskazanie jednego obiektu stuknięciem, szkicem albo opisem i edycję przy nietkniętym otoczeniu; rozbicie płaskiego obrazu na warstwy (tło, obiekty, tekst) z uzupełnieniem tego, co było zasłonięte; kolor heksadecymalny i nazwę kroju; przezroczyste tło; wyjście SVG w API i w Google Flow, z edytowalnym tekstem oraz cieniami i odbiciami, które reagują na scenę. Poprawione, według wpisu: zgodność wieloturowej edycji, rozpoznawalność postaci i produktu, tekst i lokalizacja napisów, jakość natywna 1K i 2K z opcją powiększenia do **4K** i **8K**, kontrola stylu wieloma obrazami odniesienia oraz wiedza o świecie przez model Gemini i wyszukiwanie.

Każdy obraz wygenerowany lub edytowany tym modelem ma niewidoczny **SynthID** i poświadczenia treści **C2PA**. Sprawdzenie pochodzenia: aplikacja Gemini, wyszukiwarka, Gemini w Chrome albo SynthID Detector.

Wdrożenie od 8 grudnia, z zastrzeżeniem wpisu, że w części produktów dostęp jest od **18. roku życia**, a zestaw funkcji zależy od produktu: aplikacja Gemini, wyszukiwarka i Gemini Notebook; dla subskrybentów Pro, Ultra i AI Pro for Education także Google Pics oraz Docs, Slides i Drive; Google Flow; narzędzia zewnętrzne wymienione we wpisie to Adobe, Comfy, Figma Weave i Unreal Engine; Antigravity i płatne API; Gemini for business. Współpraca z Zaha Hadid Architects i Temim Cokerem jest zapowiedzią prac, nie raportem z wynikiem.

**Źródła:**

- [Google — Nano Banana 3, 8.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)

### 1.8. OpenAI i AWS: dostęp na Bedrocku, bez nowego modelu (1 grudnia 2026)

Poranny przegląd z 2 grudnia napisał, że tydzień nie przyniósł nowego modelu frontierowego OpenAI. To zdanie nadal jest trafne. Wpis **„OpenAI and AWS expand partnership at re:Invent”** jest datowany **1 grudnia 2026** i do tamtego pliku nie wszedł. Nie ma w nim karty modelu, ceny, okna kontekstu ani wyniku.

Nowe względem poprzedniego przeglądu jest rozmieszczenie modeli już znanych. Uprawnieni klienci AWS dostają na Amazon Bedrock **GPT-6 Cyber** przez Daybreak Red oraz **GPT-6 Sol** i **GPT-6 Luna** przez Daybreak Blue. **GPT-6.2 Cyber** jest „coming soon”: wpis mówi o silniejszym wyniku zadań cybernetycznych i oszczędniejszym zużyciu tokenów i nie podaje nic więcej. Tych dwóch przymiotników nie da się tu zamienić na liczbę.

Osobno, nadal bez nowej karty:

- do **25 mln USD** kredytów AWS finansowanych przez OpenAI dla uprawnionych klientów w usługach istotnych, do **50 tys. USD** na klienta, na kwalifikujące się modele Daybreak na Bedrock; kredyty wygasają **31 marca 2027**; to nie jest cennik;
- AWS Continuum dla podatności w kodzie jest ogólnie dostępny w Daybreak; używa dowodów ze środowiska AWS klienta, w tym ścieżek sieciowych i uprawnień, żeby ocenić, które podatności da się wykorzystać, zanim zespół uzna je za priorytet; deweloper może przenieść znalezisko do Codexa przez Daybreak i sam decyduje, czy scalić poprawkę;
- inferencja modeli OpenAI w centrach danych klienta przez Amazon Bedrock i AWS AI Factories: AWS stawia i prowadzi wydzieloną infrastrukturę, a prompty i odpowiedzi są przetwarzane w obrębie zabezpieczeń klienta.

Wpis podaje JPMorgan Chase jako przykład użycia modeli Cyber OpenAI na Bedrock do red teamingu i testów penetracyjnych. Zespół banku ma szybciej przejść od sygnału do oceny reakcji i sam decyduje, co zmienić. Cytaty Robinhoda i Notion dotyczą jakości poprawek w ich ocenach. Ten przegląd nie opisuje scenariuszy testów, łańcuchów wykorzystania podatności ani budowy Continuum.

**Źródła:**

- [OpenAI — rozszerzenie współpracy z AWS, 1.12.2026](https://openai.com/index/openai-aws-reinvent-2026/)
- [OpenAI Academy — relacja z 2.12.2026, ten sam anons](https://academy.openai.com/public/clubs/openai-on-aws/blogs/openai-on-amazon-bedrock-whats-new-at-aws-reinvent)

---

## 2. Zastosowania AI w prawie i wymiarze sprawiedliwości

W tym oknie są cztery nowe instrumenty lub wdrożenia sądowe z różnych porządków oraz jeden polski plan, który nie jest jeszcze przepisem. Nowy Meksyk przyjmuje wytyczne dla sędziów, pracowników, adwokatów i stron bez pełnomocnika. CEPEJ ogłasza wytyczne o dowodach tworzonych lub zmienianych przez AI i tego samego tygodnia przyjmuje nowe wytyczne o egzekucji, w których cyfryzacja i AI są jednym z nowych tematów. Sądy DIFC w Dubaju uruchamiają platformę CourtX. W Polsce koordynator informatyzacji sądów mówi Dziennikowi Gazecie Prawnej o projektach uzasadnień dopiero po wydaniu orzeczenia. Żaden z tych tekstów nie oddaje rozstrzygnięcia modelowi.

### 2.1. Nowy Meksyk: wytyczne Sądu Najwyższego (4 grudnia 2026)

**4 grudnia 2026** Sąd Najwyższy Nowego Meksyku wydaje postanowienie **nr S-1-AO-2026-00030**, „In the Matter of the Adoption of Artificial Intelligence Guidelines”. Pieczęć i świadectwo wskazują ten sam dzień. Adnotacja wpływu na odpisie: 4 grudnia 2026, 15:13, biuro clerk. Zgodni: Chief Justice Julie J. Vargas oraz sędziowie Michael E. Vigil, C. Shannon Bacon, David K. Thomson i Briana H. Zamora. Wytyczne wchodzą **natychmiast**. Trzy załączniki: sądownictwo, strony bez pełnomocnika, adwokaci i kancelarie. W adresie URL załącznika o stronach bez pełnomocnika, na stronie administracyjnej sądu, jest literówka pliku: „Self-Respresented”.

Wspólna definicja narzędzia AI: system komputerowy symulujący zadania wymagające ludzkiej inteligencji, w tym uczenie maszynowe, przetwarzanie języka, modele generatywne i technologie pokrewne, który analizuje informację albo tworzy tekst, dane, obraz, predykcję, rekomendację lub inne wyjście.

**Sędziowie i pracownicy sądów.** Za dokładność faktów, podstaw prawnych, cytatów i wniosków odpowiada konkretny sędzia lub pracownik. Narzędzia, z których korzysta sądownictwo, zatwierdza Judicial Information Division, zanim zostaną użyte. Funkcje AI w programach już zatwierdzonych wolno używać, o ile mieszczą się w polityce. Zatwierdzenie nie zwalnia z obowiązku poznania granic narzędzia. Sędzia nie może zastąpić narzędziem uznania sędziowskiego i musi sam przejrzeć także to, co przygotował pracownik, a co sędzia włącza do własnego opracowania. Nadużycie może naruszać Rule 21-102 NMRA i skończyć się sankcją aż do usunięcia z urzędu. Pracownikowi grozi odpowiedzialność dyscyplinarna aż do zwolnienia.

Siedem punktów dla sędziów, każdy powiązany z kanonem: niezależność i bezstronność; zgodność twierdzeń z prawem i czytelność uzasadnienia; zakaz wprowadzania informacji niepublicznej do narzędzia bez odpowiednich zabezpieczeń (Rule 21-305 NMRA); zakaz pogłębiania uprzedzeń; **zakaz odrzucania materiału tylko dlatego, że powstał przy pomocy AI**, przy możliwości sprawdzenia, czy użyto jej odpowiedzialnie; nadzór nad osobami, które sędzia nadzoruje, także przy nominacjach i zatrudnieniu; znajomość wytycznych dla adwokatów i stron. Ostatni punkt jest ostrzejszy niż sama zachęta do ostrożności: poszczególne sądy i sędziowie **nie przyjmują reguł surowszych** niż te wytyczne, w tym obowiązku ujawniania użycia AI ani certyfikatu dotyczącego narzędzi. Nie blokuje to reakcji na nadużycie w konkretnej sprawie.

Pracownicy używają narzędzi tylko w granicach polecenia. Nie wprowadzają do narzędzia akt utajnionych, chronionych ani danych osobowych, dopóki narzędzie nie jest do tego zatwierdzone. Nie udzielają porady prawnej, nie rekomendują strategii i nie piszą argumentów dla strony.

**Adwokaci.** Za pismo odpowiada składający, niezależnie od tego, czy ma pełnomocnika. Wytyczne nie uchylają Rule 1-011 NMRA ani zasad etyki. Sześć zasad minimalnych: osobista odpowiedzialność, także za personel; weryfikacja podstaw, cytatów, faktów, procedur, obliczeń i streszczeń; dane poufne, objęte tajemnicą, utajnione i osobowe tylko w narzędziu zatwierdzonym do takiego użycia; świadomość obciążenia danych treningowych; przegląd dostawcy, retencja i cyberbezpieczeństwo; kompetencja. Kompetencja jest policzona: co najmniej **trzy godziny** kształcenia ustawicznego o narzędziach AI **co drugi rok** oraz lektura regulaminu każdego narzędzia używanego w praktyce. Z klientem trzeba, gdy jest to właściwe, rozmawiać o użyciu AI przez adwokata i przez klienta, w tym o ryzyku ujawnienia tajemnicy. Wynagrodzenie ma pozostać rozsądne: nie obciąża się klienta czasem ani produktem wygenerowanym przez AI poza tym, co odpowiada rozsądnej ocenie zawodowej, przeglądowi, nadzorowi i wartości dla klienta. Wytyczne **nie rozstrzygają**, czy prompty, wyjścia i historia zapytań są objęte tajemnicą, podlegają ujawnieniu albo są dowodem. Komentarz komitetu: porównać wyjście ze źródłem pewnym, rozumieć tekst, nie zakładać poprawności, sprawdzić fakty i odesłania do akt.

**Strony bez pełnomocnika.** Podpis lub wniesienie pisma jest poświadczeniem, że strona przeczytała cały dokument, że fakty są prawdziwe według jej wiedzy po rozsądnym sprawdzeniu, że argumenty prawne przejrzano niezależnie, że cytowane konstytucje, ustawy, rozporządzenia, reguły i orzeczenia istnieją i są oddane wiernie, oraz że pismo nie służy celowi niewłaściwemu. Sąd traktuje pismo przygotowane z AI jak każde inne. Przed złożeniem strona sprawdza, że każda sprawa istnieje, każdy cytat jest dokładny, każda cytata kompletna, a każdy przepis aktualny. Sfabrykowane lub istotnie błędne podstawy mogą skończyć się sankcją. Do narzędzia nie wprowadza się, o ile ustawa lub sąd nie zezwolą, informacji ustawowo poufnych, akt utajnionych, danych osobowych ponad potrzebę, informacji objętych przywilejem ani danych wrażliwych o małoletnich i osobach chronionych. System AI nie jest adwokatem. Wytyczne odsyłają do samopomocy sądu, pomocy prawnej i adwokatów oraz podają Modest Means Helpline (505-797-6013 i 888-857-9935) oraz New Mexico Courts Helpline (855-268-7804), ta druga z informacją prawną, nie z poradą.

**Źródła:**

- [Postanowienie S-1-AO-2026-00030, 4.12.2026](https://supremecourt.nmcourts.gov/wp-content/uploads/sites/2/2026/12/Order-No.-S-1-AO-2026-00030-In-the-Matter-of-the-Adoption-of-AI-Guidelines-attest.pdf)
- [Załącznik 1 — wytyczne dla sądownictwa](https://supremecourt.nmcourts.gov/wp-content/uploads/sites/2/2026/12/Attachment-1-to-Order-No.-S-1-AO-2026-00030-Guidelines-for-the-Use-of-AI-for-the-Judiciary.pdf)
- [Załącznik 2 — strony bez pełnomocnika (nazwa pliku sądu: Self-Respresented)](https://supremecourt.nmcourts.gov/wp-content/uploads/sites/2/2026/12/Attachment-2-to-Order-No.-S-1-AO-2026-00030-Guidelines-for-the-Use-of-AI-for-Self-Respresented-Litigants.pdf)
- [Załącznik 3 — adwokaci i kancelarie](https://supremecourt.nmcourts.gov/wp-content/uploads/sites/2/2026/12/Attachment-3-to-Order-No.-S-1-AO-2026-00030-Guidelines-for-the-Use-of-AI-for-Lawyers.pdf)
- [Lista zarządzeń administracyjnych sądu](https://supremecourt.nmcourts.gov/rules-forms-files/administrative-orders/)

### 2.2. Rada Europy, CEPEJ: dowód z AI, w tym deepfake (komunikat 8 grudnia 2026)

**8 grudnia 2026** portal Rady Europy publikuje komunikat Europejskiej Komisji na rzecz Efektywności Wymiaru Sprawiedliwości (CEPEJ) ze Strasburga: wytyczne o dowodach wytworzonych lub przetworzonych przy użyciu sztucznej inteligencji, w tym o deepfake’ach, w postępowaniach sądowych. Bezpośrednie pobranie tej strony 9 grudnia zwróciło HTTP 403. Treść poniżej pochodzi z tekstu komunikatu odczytanego tego samego dnia inną drogą. **Pełnego PDF wytycznych w tym przeglądzie nie otwarto.** Nie wolno więc dopisywać do nich zasad z wytycznych CEPEJ o generatywnej AI dla sądów, przyjętych 4–5 grudnia 2025 roku. To inny, zeszłoroczny dokument.

Komunikat z 8 grudnia podaje cztery zasady:

- dowodu nie wyłącza się tylko dlatego, że przy jego wytworzeniu lub przetworzeniu użyto AI;
- za fakty, prawo i rozstrzygnięcie odpowiada sąd;
- kwestionowanie autentyczności ma szanować gwarancje rzetelnego procesu, w tym kontradyktoryjność i równość broni;
- sądy mają radzić sobie zarówno ze spreparowanym dowodem, jak i z „dywidendą kłamcy”: nieuzasadzoną nieufnością wobec dowodu autentycznego.

Adresaci: praktycy, zwłaszcza osoby prowadzące postępowanie. Cel komunikatu: ocenić dowód elektroniczny tak, żeby ograniczyć skutek dowodu sfabrykowanego lub przerobionego i jednocześnie nie pozwolić, by autentyczny dowód został zdyskredytowany samym podejrzeniem. Komunikat mówi, że materiał audiowizualny i udział zdalny nie mogą być już przyjmowane jako autentyczne bez weryfikacji, a generatywna AI potrafi wytworzyć lub zmienić obraz, dokument, wiadomość, zapis czatu, metadane i inną treść cyfrową.

**Źródła:**

- [Rada Europy — komunikat CEPEJ, Strasburg, 8.12.2026](https://www.coe.int/en/web/portal/-/guidelines-on-ai-influenced-evidence-including-deepfakes-in-judicial-proceedings)
- [Portal wiadomości Rady Europy, wpis z 8.12.2026](https://www.coe.int/en/web/portal/news-2026)

### 2.3. CEPEJ: nowe wytyczne o egzekucji, z tematem cyfryzacji i AI (plenarne 3–4 grudnia 2026)

To drugi, osobny dokument CEPEJ z tego samego tygodnia. Nie dotyczy deepfake’ów jako dowodu w sprawie. Międzynarodowa Unia Komorników Sądowych (UIHJ) opisuje 7 grudnia 2026 udział w posiedzeniu plenarnym CEPEJ w Strasburgu **3 i 4 grudnia 2026**, na którym przyjęto nowe wytyczne o egzekucji. UIHJ była w grupie redakcyjnej. **Tekstu wytycznych ten przegląd nie czytał.** Poniżej jest tylko to, co podaje relacja UIHJ, nie treść rozdziału o AI.

Wobec wytycznych z 2009 roku nowy tekst ma **192** wskazówki zamiast 82, słownik **53** haseł zamiast 22 i pięć rozdziałów: wprowadzenie, rola sądów w egzekucji, komornik lub organ egzekucyjny, ramy egzekucji oraz środki i mechanizmy. Sześć nowych tematów wymienionych przez UIHJ: cyfryzacja i AI w egzekucji, egzekucja transgraniczna, mediacja i ADR, egzekucja z aktywów cyfrowych, środki zabezpieczające oraz licytacje elektroniczne. Relacja zapowiada, że wytyczne zostaną przedstawione szczegółowo później. Dopóki nie ma tekstu, nie da się powiedzieć, co dokładnie CEPEJ zaleca sądom przy AI w egzekucji.

**Źródła:**

- [UIHJ — przyjęcie wytycznych o egzekucji, 7.12.2026](https://www.uihj.com/2026/12/07/adoption-of-the-new-cepej-guidelines-on-enforcement-during-the-cepejs-47th-plenary-meeting/)

### 2.4. Dubaj, sądy DIFC: CourtX (8 grudnia 2026)

**8 grudnia 2026** sądy Dubai International Financial Centre ogłaszają **CourtX**, platformę zbudowaną z Microsoftem, pokazaną na GITEX Global. Depesza agencji WAM jest z 8 grudnia, 11:52 czasu lokalnego (+04). Komunikat prasowy niesie też Zawya.

Trzy agenty: asystent badań dla sędziów (Judicial Research Assistant), asystent rejestru (Registry Assistant) i asystent obsługi stron (Court Services Assistant), ten ostatni na stronie sądów. Asystent sędziego przegląda materiały sprawy, w tym stanowiska, argumenty, dowody i historię procesową, i wskazuje prawa DIFC, regulamin, practice directions i orzecznictwo. Wyjście podlega niezależnej ocenie sędziego. Sędzia zachowuje rozstrzygnięcie, ustalenia i prawo poprawienia oraz zatwierdzenia tekstu wygenerowanego przez AI. Asystent rejestru podaje zatwierdzoną informację procesową i pomaga pisać rutynową korespondencję. Asystent stron pomaga znaleźć formularz i wymóg formalny oraz informację procesową i **nie udziela porady prawnej**.

Komunikat mówi wprost, że wszystkie funkcje są pomocnicze. CourtX nie rozstrzyga sprawy, wniosku ani prawa. Ma opierać się na zatwierdzonych źródłach, podawać odesłania do sprawdzenia i chronić informacje poufne. Justice Omar Al Mheiri, dyrektor sądów DIFC, mówi, że decyzje zostają przy właściwych sędziach. Amr Kamel z Microsoft UAE mówi o bezpieczeństwie, nadzorze i kontroli sędziów oraz urzędników.

Liczby w komunikacie są oczekiwaniem, nie pomiarem po wdrożeniu: do **50%** krótszy czas uzupełnienia wniosku, do **40%** mniej wniosków zwracanych lub odrzucanych, do **35%** mniej rutynowych zapytań do rejestru, dostęp do informacji procesowej przez całą dobę.

Osobno, tego samego dnia, The National cytuje zastępczynię dyrektora Amnę Al Owais. Poza tym, co jest w komunikacie, mówi ona o **planie** przeglądu testamentów osób niemuzułmańskich przy pomocy AI, po wzroście popytu na tę usługę, który opisuje jako potrojenie w ciągu roku. Nie podaje terminu. Decyzję przeglądu zostawia urzędnikom compliance. To nie jest uruchomiony moduł CourtX.

**Źródła:**

- [WAM — CourtX, 8.12.2026](https://www.wam.ae/en/article/c3ncxkp-difc-courts-launches-courtx-advance-enabled)
- [Zawya — komunikat sądów DIFC](https://www.zawya.com/en/press-release/companies-news/difc-courts-launches-courtx-at-gitex-global-to-advance-ai-enabled-judicial-services-2863255)
- [The National — wywiad, 8.12.2026](https://www.thenationalnews.com/future/technology/2026/12/08/gitex-2026-difc-courts-unveils-courtx-digital-assistant-and-plans-ai-reviews-for-non-muslim-wills/)

### 2.5. Polska: plany Ministerstwa Sprawiedliwości co do uzasadnień (wywiad DGP z 7 grudnia, depesza PAP z 8 grudnia)

To nie jest ustawa, rozporządzenie ani zarządzenie sądowe. **7 grudnia 2026, 21:00**, Dziennik Gazeta Prawna publikuje wywiad Renaty Krupy-Dąbrowskiej z prof. Jackiem Gołaczyńskim, prezesem Sądu Apelacyjnego we Wrocławiu i koordynatorem ds. informatyzacji sądów przy Ministrze Sprawiedliwości. Tytuł: „AI wkroczy do sądów w przyszłym roku”. Pełnego wywiadu nie odczytano: strona DGP po leadzie zasłania resztę (w odczycie: „Pozostało 99% treści”).

Lead widoczny na stronie, przypisany Gołaczyńskiemu: resort rozważa szersze użycie sztucznej inteligencji w sądach, między innymi do przygotowywania projektów uzasadnień wyroków, a korzystanie z tych narzędzi będzie dopuszczalne dopiero po wydaniu orzeczenia.

Depesza PAP z **8 grudnia 2026, 7:35**, w relacji Bankier.pl, powtarza ten sam cytat w dłuższym brzmieniu: „Korzystanie z nich będzie dopuszczalne dopiero po wydaniu orzeczenia w sprawie. Chodzi o to, aby samo rozstrzygnięcie zapadało wyłącznie przy udziale sędziego, natomiast sporządzenie uzasadnienia mogło odbywać się przy wsparciu sztucznej inteligencji”. PAP przypisuje gazecie, nie jako osobny cytat Gołaczyńskiego, listę czynności rutynowych: sprawdzanie wartości przedmiotu sporu, wnioski o zwolnienie od kosztów i o pełnomocnika z urzędu oraz wstępne określanie rodzaju sprawy, na przykład cywilnej albo gospodarczej. Wydawnictwa prawnicze mają według tej relacji moduły AI w systemach informacji prawnej, sądy je testują i od przyszłego roku mają z nich korzystać. Równolegle Sąd Apelacyjny we Wrocławiu, w ramach Portalu Orzeczeń Sądów Powszechnych, przygotowuje wewnętrzną bazę wiedzy tylko dla sądów. PAP, powołując gazetę, podaje dostępność na **czerwiec 2027**. Osobny cytat: „Każda wygenerowana odpowiedź będzie wymagała weryfikacji przez sędziego”.

Angielska notka Polskiego Radia z 8 grudnia, 17:00, też oparta na PAP, skraca czerwiec 2027 do „June” bez roku i zbija listę czynności rutynowych do liczenia kosztów oraz wstępnego sortowania spraw. Tam, gdzie brzmienia się różnią, ten przegląd trzyma się depeszy polskiej i widocznego leadu DGP, nie skrótu angielskiego. Nagłówek Bankiera („Ministerstwo wdraża”) jest mocniejszy niż lead DGP („rozważamy”) i niż zdanie PAP o trwających dyskusjach nad zakresem i zasadami. Stan na 9 grudnia: plan opisany w wywiadzie, nie opublikowany akt.

**Źródła:**

- [DGP — wywiad, znacznik 7.12.2026, 21:00; pełny tekst za paywallem](https://edgp.gazetaprawna.pl/prawo/prawnik/artykuly/11413451,ai-wkroczy-do-sadow-w-przyszlym-roku.html)
- [Bankier.pl — depesza PAP, 8.12.2026, 7:35](https://www.bankier.pl/wiadomosc/sztuczna-inteligencja-w-polskich-sadach-napisze-projekty-uzasadnien-wyrokow-9240279.html)
- [Polskie Radio, sekcja angielska — skrót PAP, 8.12.2026, 17:00](https://www.polskieradio.pl/395/7789/artykul/3761451,poland-plans-ai-tools-to-help-judges-draft-grounds-for-rulings)

---

## Sprawdzone i świadomie pominięte

- **Gemini Robotics 2.5.** Strona DeepMind jest datowana **10 listopada 2026**. Agregatory, które kładą ją na 6 grudnia, nie przesuwają premiery. Pilot Mercedesa i Apptronika oraz wynik 96% należą do wpisu listopadowego i nie są tu streszczane.
- **Cennik i wycofanie Gemini 4 Argon po 30 listopada** zostały zapisane już wcześniej. Nie są nowym ogłoszeniem z tego okna.
- **GPT-6.2 Astra i Sol** zostają przy premierze z 17 listopada. Zdanie o GPT-6.2 Cyber w punkcie 1.8 nie przenosi ich tabeli wyników.
- Katalogi z tego tygodnia wymieniają też InfiX-V1, HappyWan, Xing4.1-Preview, Vegę Niantic, MiniCPM5, Asha Multiverse i Nex N3. Nie czytano ich komunikatów pierwotnych, więc nie weszły do części pierwszej.
- Wzmianka rankingowa o Grok 4.7 nie została sprawdzona na stronie ewaluacji. Sam model leży poza tym oknem.
- Okólnik marokańskiej Najwyższej Rady Władzy Sądowniczej, w relacjach prasowych z datą 30 listopada, nie został odczytany z tekstu urzędowego. Nie wraca jako wiadomość z grudnia.
- Praktyka Irlandii Północnej nr 06/2026 jest z 23 listopada 2026 i wchodzi w życie 6 stycznia 2027. To nie jest instrument z tego okna.
- Wytyczne CEPEJ o generatywnej AI dla sądów, CEPEJ(2025)18Final, pochodzą z grudnia 2025 roku.
