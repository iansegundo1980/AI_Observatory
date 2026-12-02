# Tygodniowy przegląd AI — 2 grudnia 2026

**Okres objęty podsumowaniem:** 25 listopada – 2 grudnia 2026
**Data publikacji podsumowania:** 2 grudnia 2026
**Repozytorium:** AI Observatory

Dokument zbiera najważniejsze wydarzenia ze świata sztucznej inteligencji z ostatniego tygodnia. Część pierwsza obejmuje przełomy technologiczne i nowe modele o istotnym znaczeniu. Część druga koncentruje się na zastosowaniach AI w prawie i wymiarze sprawiedliwości — zwłaszcza w sądach oraz rozwiązaniach w różnych krajach. Przy każdej informacji podano linki źródłowe do weryfikacji.

Poprzedni opublikowany przegląd zamyka okno **18–25 listopada 2026** i powstał rano 25 listopada. Niniejszy dokument go nie powtarza. Nie opisuje od nowa Gemini 4 Neon, oferty publicznej Anthropic, Inkling 2 Mini, Sarvam-105B-1711, GLM-5.4, qwen-audio-3.1-live, MAGI-2, SWE-2.1, SenseNova U1.6 ani WorldGPT. Nie wraca też do spraw sądowych z tamtego pliku: Kenii, Madhya Pradesh, Australii, Ohio, Pierwszego Okręgu, Florydy i stanu naboru do Społecznej Rady na ranek 25 listopada.

Dwa fakty z samego brzegu poprzedniego okna nie weszły do porannego tekstu z 25 listopada i są tu oznaczone datą: opinia CCJE nr 29, przyjęta 25 listopada w Strasburgu, oraz komunikat Sądu Najwyższego Illinois z 24 listopada o stałym komitecie ds. AI. Osobno, z wyraźną datą 16 listopada, jest konsultacja Komisji Europejskiej w sprawie szablonu oceny wpływu na prawa podstawowe. Ogłoszono ją w oknie 11–18 listopada, dwa kolejne przeglądy jej nie odnotowały, a termin zgłoszeń do testów wypada 4 grudnia.

Liczby benchmarków podane niżej, o ile nie zaznaczono inaczej, pochodzą od vendora z wpisu premierowego, karty modelu albo komunikatu odczytanego 2 grudnia 2026. Niezależna replikacja w momencie publikacji tego przeglądu na ogół jeszcze nie istnieje. Wyników z różnych laboratoriów nie należy składać w jeden ranking: konfiguracje, daty pomiaru, wysiłek rozumowania i harnessy się nie pokrywają. Tam, gdzie wpis jednego laboratorium podaje wynik cudzego modelu, jest to pomiar autora wpisu.

---

## 1. Ogólne przełomy i nowe modele AI o istotnym znaczeniu

Tydzień nie przynosi nowego modelu frontierowego od OpenAI, Anthropic ani Google w rodzinie Gemini. Największe premiery wag to **Amazon Ergo** (1 grudnia), otwarty model komórkowy **CellGemma** DeepMind (1 grudnia), czteromiliardowy agent badawczy **DR Tulu 2** Allen Institute for AI (1 grudnia) oraz multimodalny enkoder **Clipstral** Mistrala (30 listopada). Tego samego 30 listopada Dario Amodei i, kilka godzin później, Sam Altman z Gregiem Brockmanem publikują eseje o tempie rozwoju modeli na granicy możliwości. 1 grudnia na GTC w Waszyngtonie NVIDIA zapowiada rodzinę **Nemotron 4**, ale wagi Super mają wejść dopiero na początku 2027 roku. Tego dnia dostępny jest natomiast biologiczny **CodonFM 5B**.

### 1.1. Amazon: Ergo (1 grudnia 2026)

**1 grudnia 2026** zespół Amazon Frontier Model Research publikuje **Amazon Ergo**, otwartowagowy model do inżynierii oprogramowania i pracy agentowej. Tego samego dnia model wchodzi na Amazon Bedrock. Karta modelu w dokumentacji Bedrock podaje datę premiery 1 grudnia 2026, odcięcie wiedzy **maj 2026**, okno kontekstu **1 mln** tokenów i maksymalną długość wyjścia **128 tys.** tokenów (131 072). Wejście i wyjście są tekstowe. Karta usługi AWS mówi wprost, że Ergo nie czyta obrazów, zrzutów ekranu ani diagramów.

Architektura z wpisu: transformer typu mixture-of-experts, **1,1 bln** parametrów łącznie i **55 mld** aktywnych na token. Infrastruktura przedtreningowa powstała według wpisu w 11 miesięcy, jest odporna na awarie i bitowo deterministyczna, a goodput w pretreningu Amazon podaje jako **96%**. Wagi są na Hugging Face. Licencja **Amazon Ergo Open-Weights License** jest według wpisu bezpłatna: można model uruchamiać, dotrenowywać, modyfikować, redystrybuować i wbudowywać w produkty komercyjne, o ile zachowa się politykę dopuszczalnego użycia. Tekst wpisu odczytany 2 grudnia nie podaje progu przychodu, od którego potrzebna byłaby osobna umowa. Tego progu ten przegląd nie dopisuje z opracowań wtórnych.

Na Bedrock, według wpisu i komunikatu AWS:

- cena za 1 mln tokenów: **1 USD** wejścia, **0,03 USD** wejścia z cache, **3 USD** wyjścia;
- ponad **400** tokenów wyjścia na sekundę na Trainium3;
- tryb Turbo na Trainium3SR, w ograniczonym podglądzie, do **2200** tokenów wyjścia na sekundę; cennik tego trybu wpis odkłada na później;
- zero data retention i zero operator access na infrastrukturze Nitro; prompty i odpowiedzi nie służą do treningu; komunikat AWS zastrzega automatyczne wykrywanie nadużyć;
- indemnizacja własności intelektualnej za wyjścia ogólnie dostępnych modeli Amazona na Bedrock, w tym Ergo;
- inferencja cross-region: wariant US zostaje w regionach US East (N. Virginia), US West (Oregon), US West (N. California) i US East (Ohio); wariant globalny może skierować żądanie także do regionów w UE i Azji i Pacyfiku; model nie jest dostępny w Chinach;
- własne wdrożenie przez SGLang lub vLLM; dostrajanie na SageMaker AI;
- narzędzia nazwane we wpisie: Claude Code, Codex, OpenCode i Kiro. Karta modelu doprecyzowuje, że Claude Code wymaga pośrednika LiteLLM.

Nagłówek wpisu mówi, że Ergo jest pierwszy wśród amerykańskich modeli otwartowagowych na wszystkich siedmiu raportowanych benchmarkach kodowania oraz pierwszy albo drugi wśród porównywanych modeli otwartowagowych. Tabela w tym samym wpisie pokazuje, że „amerykański” i „wszystkie otwarte” to nie to samo. Na kilku wierszach wyżej jest **Kimi K3.1 Pro**, model spoza USA. Wybrane komórki, wyłącznie jako pomiar Amazona albo — tam, gdzie wpis stawia znak † — jako wynik z niezależnego publicznego rankingu przywołanego przez Amazona:

| Benchmark | Ergo | Najwyższy wynik otwarty w tabeli | Zamknięte modele odniesienia |
| --- | --- | --- | --- |
| FMR-Bench, AI SWE, pass@1 (zbiór wewnętrzny) | **65,4**, najlepszy otwarty | Kimi K3.1 Pro 58,6 | Opus 5.5 **85,3**; GPT-6 Astra 80,8; Fable 5.2 78,7 |
| Ultra Long Horizon, pass@1 | **20,5**, najlepszy otwarty | Kimi 13,1 | Fable 5.2 **72,6**; Opus 5.5 60,1; GPT-6 Astra 44,9 |
| DeepSWE, pass@1 | 74,2 | Kimi **77,9** | Fable 5.2 75,2; Opus 5.5 71,3; GPT-6 Astra 71,2 |
| FrontierSWE v2 | **31,5**, najlepszy otwarty | Kimi 29,3 | Fable 5.2 69,9 †; GPT-6 Astra 65,5 †; Opus 5.5 62,3 † |
| Terminal-Bench 4.0, pass@1 | 46,2 | Kimi **63,3** | Fable 5.2 i Opus 5.5 po **65,2** †; GPT-6 Astra 58,3 |
| Terminal-Bench Science 0.1, pass@1 | 21,3 (miejsce 4 na wykresie wpisu) | Kimi **35,7** | Fable 5.2 **70,2**; GPT-6 Astra 67,9; Opus 5.5 61,2 |
| AutomationBench-AA | 70,0 † | Kimi **73,3** † | Fable 5.2 **76,4** † |
| GDPval-AA 1.0 | 86,2 | Kimi **89,0** | Opus 5.5 **90,8** |

Na wewnętrznym AI SWE wpis podaje też czas i koszt zadania: Ergo **14,3 minuty** i **1,41 USD**, Kimi K3.1 Pro **21,7 minuty** i **1,58 USD**. Zdanie wpisu nazywa to wynikiem o 50% szybszym i o około 10% tańszym. Zamknięte modele bieżącej generacji zostają na tym zbiorze wyraźnie wyżej (Opus 5.5 85,3 i GPT-6 Astra 80,8 wobec 65,4). Na Ultra Long Horizon różnica wobec Fable 5.2 jest jeszcze większa: 20,5 wobec 72,6. Twierdzenia o efektywności przedtreningu — 19,6 raza wobec Kimi K2 Base na kodzie i 5,9 raza na dokumentach — Amazon mierzy na własnych, niepublicznych zbiorach held-out. Nie są publicznym rankingiem.

Wpis opisuje też oceny bezpieczeństwa: treści szkodliwe, zachowanie agenta i prywatność, a z wyspecjalizowanymi firmami — ofensywne operacje cybernetyczne, CBRN, utratę kontroli i szkodliwą manipulację, w ramach Frontier Model Safety Framework Amazona. Pełny raport bezpieczeństwa jest zapowiedziany, nie załączony. Ten przegląd nie podaje scenariuszy tych testów. Przy wagach otwartych karta usługi przenosi obowiązek zabezpieczenia własnego wdrożenia na tego, kto model hostuje albo dostraja.

**Źródła:**

- [Amazon — Introducing Amazon Ergo, 1.12.2026](https://www.aboutamazon.com/amazon-ergo)
- [AWS — karta modelu Amazon Ergo-1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [AWS — karta usługi Amazon Ergo, stan na 1.12.2026](https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html)
- [AWS — What’s New, Ergo na Bedrock, 1.12.2026](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)

### 1.2. Google DeepMind: CellGemma (1 grudnia 2026)

**1 grudnia 2026** Shekoofeh Azizi i Joelle Barral ogłaszają **CellGemma**, otwarty model fundamentowy do przewidywania odpowiedzi komórek ludzkich na kandydatów na leczenie. Architektura to **Gemma 4 E4B**. Wpis mówi, że model mieści się na jednym współczesnym GPU stacji roboczej i nie wymaga klastra chmurowego do dużych wirtualnych przesiewów. Licencja: **Apache 2.0**. Wagi i narzędzia są na Hugging Face, w Google Colab i w Google AI Studio. Tytuł preprintu podany we wpisie: „Predicting Transcriptional Responses to Diverse Perturbations with CellGemma”.

Trening, według wpisu: ponad **564 mln** stanów komórek. Model przewiduje reakcję na cztery klasy interwencji: leki małocząsteczkowe, cytokiny, perturbacje CRISPR i realne terapie z zestawów guzów pacjentów. Potrafi też modelować kombinacje zmian genetycznych. Wpis podaje trzy wybory projektowe: osobny token dla niemal **20 tys.** genów, tak że gen nie jest cięty na kawałki; kontekst biologiczny w postaci struktury molekularnej leku albo lokalnej sieci białkowej; oraz lista tylko tych genów, które schodzą w górę albo w dół względem przeciętnej odpowiedzi, a nie całego tła. W skali: CellGemma ma jedną szóstą ubiegłorocznego modelu 27 mld parametrów i według wpisu wyłapuje prawie **50%** więcej prawdziwego sygnału biologicznego niż prosta średnia statystyczna. W badaniu DeepMind jest jedynym modelem, który przebija średnią populacyjną we wszystkich **32** ewaluacjach zmiany aktywności genów.

Część laboratoryjna jest dowodem koncepcji, nie badaniem klinicznym, i pochodzi od DeepMind oraz partnerów akademickich. Pytanie: czy da się uwrażliwić komórki guza z niską albo niewykrywalną ekspresją antygenu **GPNMB** na ludzkie limfocyty CAR T skierowane w ten antygen. CellGemma wykonała ponad milion wirtualnych symulacji: przesiew niemal 20 tys. genów i 15 tys. leków. Wytypowane leki podniesły białko GPNMB na liniach komórkowych raka tarczycy. Po podaniu leku ko-kultura z CAR T usuwała komórki guza; same CAR T tego nie robiły. Wpis nie podaje niezależnej replikacji ani odległości od zastosowania klinicznego.

**Źródła:**

- [Google — CellGemma, 1.12.2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)

### 1.3. Ai2: DR Tulu 2 i DR-Anything (30 listopada – 1 grudnia 2026)

**30 listopada 2026** Allen Institute for AI otwiera tydzień „Beyond the Model” czterema otwartymi wydaniami. **1 grudnia 2026** wychodzi drugie z nich: **DR Tulu 2**, agent głębokiego researchu, oraz framework **DR-Anything**, który buduje lokalne, symulowane środowiska wyszukiwania.

Model **DR-Tulu2-4B** ma **4 mld** parametrów. Ai2 pisze, że trening poszedł od razu w uczenie ze wzmocnieniem, bez destylacji z przykładów nauczyciela, od bazy **Qwen3.5-4B**. Okno kontekstu w treningu: **128 tys.** tokenów. Do **150** wywołań narzędzi na próbę. Dla porównania wpis mówi, że wcześniejsze otwarte agenty DR trenowały na oknach 16–64 tys. tokenów i czasem na zaledwie 10 wywołaniach. Dwa narzędzia: wyszukiwanie (snippet z 10 wyników) i webterminal (pełna strona oraz polecenia w rodzaju grep i head). Wagi, środowiska, dane i kod są publiczne.

DR-Anything startuje od kolekcji dokumentów i ziaren. Generuje pytania i kryteria oceny, dorzuca strony z sieci, żeby środowisko nie było sterylne, i serwuje je lokalnie. Retriever to BM25, świadomie słabszy. Ai2 podaje, że słabszy retriever zmusza agenta do lepszego szukania. W eksperymentach **100** pytań wystarczało, by poprawić agenta na nowym zadaniu. Koszt API wyszukiwania w podanym przebiegu: **17,52 USD** w symulacji wobec **4548 USD** na żywej sieci; średnie czekanie na wyszukiwanie **0,8 s** wobec **186 s**. Dla pierwotnego DR Tulu same opłaty API wyszukiwania Ai2 szacuje na około **5000 USD** na przebieg, przy rzędu **10 mln** zapytań.

Wyniki są pomiarem Ai2, nie wspólną tabelą laboratoriów:

- na 9 z 10 benchmarków DR-Tulu2-4B jest według wpisu najlepszy wśród ocenianych otwartych agentów DR; wyjątek to BrowseComp-Plus, gdzie Tongyi DeepResearch z osobnym sumatyzatorem prowadzi **53,6** do **53,1**;
- średnio **+9,7** punktu wobec Tongyi DeepResearch z sumatyzatorem stron, na dziesięciu benchmarkach obejmujących sieć, finanse i naukę;
- ponad **8** punktów średnio powyżej agenta zbudowanego na Nemotron 3 Super 120B-A12B;
- średnia **49,3** wobec **50,2** dla Qwen3.5-397B-A17B, czyli modelu o niemal stukrotnie większej liczbie parametrów; mniejszy model jest wyżej na BrowseComp-Plus, FrontierScience-Research, DRB-II i GAIA;
- po 200 aktualizacjach symulacja nie ustępuje treningowi na żywej sieci: BrowseComp **37,3** wobec **34,4**, FinSearchComp **53,5** wobec **49,1**, FrontierScience-Research **23,7** wobec **22,7**; średnia z tych trzech **38,2** wobec **35,4**;
- kolejne etapy treningu (General Web, Science, Finance) podnoszą średnią z dziesięciu benchmarków z **30,8** dla modelu startowego do **42,7**, **44,3** i **49,3**;
- bez wyszukiwania DR-Tulu2-4B ma **7,9** wobec **6,9** bazy, a z wyszukiwaniem **48,8** wobec **31,4**; w tym samym ujęciu, na dziewięciu benchmarkach, GPT-6.1 Sol ma według Ai2 **37,3** bez wyszukiwania i **65,7** z wyszukiwaniem.

Wpis zastrzega, że podczas ewaluacji na żywej sieci wyłączono Hugging Face z wyników i odczytów stron, bo leżą tam niektóre benchmarki. Dodanie osobnego modelu 30 mld parametrów do streszczania stron podnosiło średnie baz o **2,0–11,7** punktu. DR-Tulu2-4B czyta strony sam, bez tego dodatkowego modelu.

**Źródła:**

- [Ai2 — Beyond the Model, 30.11.2026](https://allenai.org/blog/beyond-the-model)
- [Ai2 — Introducing DR Tulu 2, 1.12.2026](https://allenai.org/blog/dr-tulu2)
- [Ai2 — karta Hugging Face DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B)
- [Ai2 — Environments for Deep Research Agents](https://allenai.org/papers/dr-tulu2)

### 1.4. Mistral: Clipstral, czyli Mistral Multimodal Embed (30 listopada 2026)

**30 listopada 2026** Mistral wydaje **Mistral Multimodal Embed**, o nazwie kodowej **Clipstral**. To nie jest generator obrazów. Jest to otwartowagowy enkoder dualny: obrazy, wideo i wielojęzyczny tekst w jednej przestrzeni osadzeń o wymiarze **1024**. Liczba parametrów: **1,24 mld**, w tym transformer wizyjny **409 mln**, enkoder czasowo-przestrzenny wideo **50 mln** i enkoder tekstu **783 mln**. Obraz idzie w natywnej rozdzielczości i proporcjach. Klip wideo w ewaluacji ma **16** klatek. Tekst nie ma stałego limitu kontekstu; tokenizer ma **131 tys.** pozycji. Licencja **Apache 2.0**. Wagi i kod inferencji są na Hugging Face, w repozytorium `mistralai/Mistral-Multimodal-Embed-1B`.

Protokół ze wpisu: 37 benchmarków (wyszukiwanie i klasyfikacja obrazu oraz wideo), porównanie z 14 otwartymi enkoderami, każdy model w swojej najlepszej rozdzielczości i transformacji. Wpis mówi, że żaden mniejszy model otwarty nie jest lepszy równocześnie w wyszukiwaniu i klasyfikacji obrazu oraz wideo, a wśród większych wyżej są tylko Qwen3-VL-Embedding (8 mld w wyszukiwaniu; 2 mld i 8 mld w klasyfikacji wideo) oraz PE-Core-G (klasyfikacja obrazu). Karta Hugging Face, odczytana osobno, mówi o 13 enkoderach do 4 mld parametrów plus Qwen3-VL-Embedding-8B jako większym odniesieniu i o drugim miejscu w klasyfikacji, za modelami 1,7–2 razy większymi. To ten sam kierunek porównania, nie drugi, niezależny ranking.

**Źródła:**

- [Mistral — Introducing Mistral Multimodal Embed, 30.11.2026](https://mistral.ai/news/mistral-multimodal-embed/)
- [Hugging Face — mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)

### 1.5. Anthropic i OpenAI: tempo modeli na granicy możliwości (30 listopada 2026)

To nie jest premiera modelu. Jest to najważniejszy w tym tygodniu spór o to, jak szybko wolno trenować następne.

Esej Dario Amodeia **„We Must Pace the Frontier, Part 2”** na stronie autora ma nagłówek „November 2026”, bez dnia. Axios i TechCrunch datują publikację na **30 listopada 2026**, poniedziałek, a wpis OpenAI z tego samego dnia jest już oznaczony datą dzienną. Ten przegląd przyjmuje 30 listopada za dzień publikacji na podstawie tych dwóch relacji i zbieżności z wpisem OpenAI. Treść bierze z eseju, nie z omówień.

Amodei szkicuje pięć elementów możliwej legislacji dla firm na granicy możliwości, nie dla małych laboratoriów:

1. oceny ryzyka także przy treningu i wdrożeniu wewnętrznym, nie tylko przy wydaniu komercyjnym, oraz publiczne ujawnianie poważnych incydentów;
2. obowiązkowe testy agencji rządowych albo licencjonowanych podmiotów trzecich, z możliwością zablokowania wydania albo treningu wewnętrznego w określonej procedurze, w tym testy ochrony wag;
3. osadzeni ewaluatorzy z dostępem zbliżonym do pracowniczego;
4. okres wstrzymania, na początek może 60–90 dni, z możliwością wydłużenia przez właściwą agencję, zanim model wyraźnie zdolniejszy zostanie użyty do podnoszenia zdolności kolejnych modeli frontierowych; wyjątki dla badań nad dopasowaniem, bezpieczeństwem i testami miałyby być wąskie;
5. tempo całej granicy możliwości, obecnie bliższe Amodeiemu w wariancie progów zdolności powiązanych z wymaganiami bezpieczeństwa niż w wariancie samego limitu compute; jako przykład agencji esej wymienia CAISSI.

Esej mówi, że federalna ustawa powinna być podłogą, nie sufitem, i że stany powinny móc iść dalej w większości obszarów. Zgodność z ustawą nie miałaby zdejmować odpowiedzialności deliktowej. Obok regulacji esej wzywa do kontroli eksportu chipów i urządzeń oraz do ustaw MATCH, AI OVERWATCH i Chip Security w ramach NDAA. Samoregulacja, według autora, nie wystarcza, bo wystarczy odstępstwo jednej firmy.

Kroki, które Anthropic opisuje jako już podjęte, esej nazywa w większości eksperymentami, nie trwałymi zobowiązaniami:

- oceny ryzyka także dla treningu i wdrożeń wewnętrznych; bramką jest dziś zatwierdzenie przez Responsible Scaling Officer, a celem jest niezależny audyt przed kontynuacją;
- opóźnienia wydań i pełnego wdrożenia wewnętrznego, gdy klasyfikatory nadużyć nie spełniały standardu przyjętego dla zdolniejszych modeli;
- eksperymentalny okres **14 dni** po treningu modelu, który przesuwa granicę zdolności: przez te dwa tygodnie model nie jest używany do badań podnoszących zdolności kolejnych modeli; prace nad bezpieczeństwem, dopasowaniem i ochroną są wyłączone; 14 dni to świadomie mniej niż legislacyjne 60–90;
- opóźnienie pretreningu następnej generacji o co najmniej **sześć tygodni**, z listopada na styczeń, żeby podnieść ochronę wag i jakość dopasowania; esej mówi, że nie było to reakcją na incydent ani na wiarygodną obawę, że incydent zaszedł; opóźnienie ma być przedłużone, jeśli w styczniu postęp nie wystarczy; mniejszych wewnętrznych prac badawczych nie wstrzymano i esej przyznaje, że odrobią one część, ale nie większość, straconego czasu;
- wcześniej przeniesiono dziesiątki osób z uczenia ze wzmocnieniem, pretreningu i inferencji do dopasowania, bezpieczeństwa, monitorowania i zabezpieczeń; teraz przenoszonych jest ponad **100** kolejnych, w tym seniorów zespołów zdolności;
- ograniczone klastry obliczeniowe, wymagane przy inferencji i treningu najbardziej wrażliwych modeli frontierowych;
- ponad **18 tys.** znalezionych i poprawionych problemów bezpieczeństwa w systemach wewnętrznych; esej sam mówi, że ta liczba jest reprezentatywna dla tego, co znajduje dziś wyszukiwanie podatności wspomagane przez AI, a nie dowodem, że Anthropic było wcześniej wyjątkowo niezabezpieczone;
- zastępowanie zależności od oprogramowania trzeciego własnym kodem, czyszczenie środowisk RL i danych przedtreningowych oraz ocena dopasowania i monitorowalności każdej istotnej nowości algorytmicznej, zanim wejdzie do treningu.

Esej chwali opublikowaną przez OpenAI miarę opartą na perplexity. Nie przytacza serii liczb. Ten przegląd też ich nie przytacza: szczegółowa krzywa leży w osobnym tekście spoza tego okna.

Tego samego **30 listopada 2026** Sam Altman, Greg Brockman i OpenAI publikują **„People must remain in control of the future”**. Dwie zasady: po pierwsze, ewoluujące limity tego, o ile superinteligencja może być sprawniejsza od ludzi, bo nawet doskonale dopasowany system może być poza rozumieniem i poza kontrolą; po drugie, przekroczenie kolejnych progów zdolności ma wymagać wykazania wystarczających zabezpieczeń. Wspólne standardy mają chronić tych, którzy zwalniają, przed karą konkurencyjną. Wpis wskazuje perplexity, obok innych ewaluacji, jako najbliższe przybliżenie „IQ modelu” i najobiecniejszą podstawę wspólnych progów. Ponieważ zdolniejsze modele jest coraz trudniej monitorować, kryterium pierwszego progu ma dotyczyć monitorowalności. Wpis mówi, że we wrześniu OpenAI wstrzymało trening i ewaluację swoich najzdolniejszych modeli, ponosząc realny koszt konkurencyjny, i że opublikowało przebieg perplexity mimo wrażliwości konkurencyjnej. Nie nazywa agencji, kary ani mechanizmu egzekucji. Zdanie zamykające: prędzej nie zbudują superinteligencji, niż zbudują ją tak, by ludzkość oddała kontrolę nad własną przyszłością. TechCrunch z tego samego dnia zauważa brak mechanizmu egzekucji i brak wzmianki o rządzie. To jest trafny opis tekstu wpisu, nie osobny fakt o modelu.

**Źródła:**

- [Dario Amodei — We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- [Axios — 30.11.2026, data publikacji eseju](https://www.axios.com/2026/11/30/new-essay-pacing-ai-delay)
- [TechCrunch — 30.11.2026](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/)
- [OpenAI — People must remain in control of the future, 30.11.2026](https://openai.com/index/people-must-remain-in-control-of-the-future)

### 1.6. NVIDIA: zapowiedź Nemotron 4 i modele wydane 1 grudnia 2026

**1 grudnia 2026**, na GTC w Waszyngtonie, NVIDIA ogłasza rodzinę otwartych modeli **Nemotron 4**. To zapowiedź, nie wydanie wag flagowca. **Nemotron 4 Super** ma być pierwszy i ma wejść na początku **2027** roku. Po nim Ultra i Lightning. Komunikat mówi o nowej architekturze, która ma utrzymać szybkość agenta przy rosnącym kontekście, oraz o do **5 razy** wyższej przepustowości Super na benchmarkach kodowania, matematyki i wielojęzyczności. To twierdzenie o modelu, którego wag 2 grudnia jeszcze nie ma. Zdanie o partnerach — CrowdStrike, Microsoft, Rockwell Automation i Salesforce — dotyczy zysków do **60%** dokładności i do **3 razy** szybszej inferencji po dotrenowaniu modeli Nemotron ich danymi. Komunikat nie przypisuje tych procentów niewydanemu Nemotron 4.

Z tej samej listy, z datą dostępności ze stopki komunikatu:

- **Nemotron 3.5 Decision**, 8 mld parametrów, model decyzji do klasyfikacji, wyboru narzędzia i eskalacji do większego modelu albo człowieka. Planowany na połowę grudnia. 1 grudnia jeszcze go nie wydano.
- **CodonFM 5B**, dostępny od razu przez NVIDIA BioNeMo, rozwijany z Arc Institute. NVIDIA nazywa go pięciokrotnym powiększeniem poprzedniego modelu 1 mld parametrów i przypisuje mu wychwytywanie „cichych” zmian w RNA oraz zastosowania od diagnostyki po projektowanie terapii, w tym CAR T. To twierdzenie vendora o narzędziu badawczym. Nie jest tym samym wynikiem laboratoryjnym co CellGemma i nie należy tych dwóch opisów sklejać.
- **Alpamayo 2 Edge**, model robotyczny **2 mld** parametrów do nawigacji poza samochodami osobowymi. Wariant jest dostępny od razu; wariant robotyczny komunikat zapowiada na ten sam tydzień.
- **GR00T 2**, światowy model akcji na Cosmosie, w wczesnym dostępie „wkrótce”, a więc 1 grudnia jeszcze nie jako ogólne wydanie. W ewaluacjach NVIDIA agent rozumujący podnosi składanie trzech zabawek do co najmniej **97%** prób, z **71–84%** bez niego. To pomiar NVIDIA na zapowiadanym modelu.

**Źródło:**

- [NVIDIA — Open Models Advance Frontier for Enterprises and Industries, 1.12.2026](https://investor.nvidia.com/news/press-release-details/2026/NVIDIA-Open-Models-Advance-Frontier-for-Enterprises-and-Industries/default.aspx)

---

## 2. Zastosowania AI w prawie i wymiarze sprawiedliwości

Tydzień jest po stronie sądów i reguł, nie po stronie nowego produktu prawniczego. Rada Konsultacyjna Sędziów Europejskich przyjmuje opinię o AI w procesie. Guardian publikuje zestawienie co najmniej 25 spraw z Anglii i Walii. Niemieckie sądy socjalne opisują falę pism generowanych przez modele. Brazylijska rada sądownictwa podaje, że generatywne AI jest już w codziennej pracy 84% ankietowanych sędziów. W Illinois stały komitet sądu najwyższego dostaje mandat, a sędzia federalna zakazuje używania AI w trakcie mowy i rozprawy. W Polsce na 2 grudnia nadal nie ma komunikatu o powołaniu Społecznej Rady. Osobno wraca, z datą 16 listopada, konsultacja unijnego szablonu oceny wpływu na prawa podstawowe.

Wyrok Family Court w sprawie Cornwall Council v M and F, [2026] EWFC 306, jest z **30 września 2026**. Komentarze z listopada nie robią z niego wydarzenia tego tygodnia i ten przegląd go nie wznawia.

### 2.1. Rada Europy: opinia CCJE nr 29 (25 listopada 2026)

**23–25 listopada 2026** w Strasburgu zbiera się 27. posiedzenie plenarne Consultative Council of European Judges. Przyjmuje **Opinion No. 29 (2026)** o użyciu sztucznej inteligencji w procesie sądowym. Tekst opinii jest datowany na Strasburg, **25 listopada 2026**. Poranny przegląd z 25 listopada jej nie odnotował. Sprawozdanie z plenarnego mówi, że przyjęcie nastąpiło z zastrzeżeniem ewentualnych poprawek redakcyjnych Biura, któremu je powierzono. Poniższe zdania biorą się z opublikowanego tekstu z datą 25 listopada.

Opinia aktualizuje definicję z opinii nr 26 (2023) w świetle art. 2 Konwencji ramowej Rady Europy o AI, prawach człowieka, demokracji i rządach prawa z 2024 roku. Obejmuje AI predykcyjne, generatywne i agentowe. Proces sądowy obejmuje administrację sprawy i samo orzekanie. Orzekanie ma zostać autonomiczne: sędzia ustala fakty, ocenia dowody, wykłada prawo i wydaje rozstrzygnięcie bez niedopuszczalnego wpływu zewnętrznego, także technologicznego.

Z odpowiedzi członków na kwestionariusz: żaden respondent nie poparł użycia AI do wydawania orzeczeń i żaden nie wskazał, że sądy tak robią. Konsens: sędzia pozostaje wyłącznie odpowiedzialny za rozstrzygnięcie, niezależnie od pomocy AI. Nadużycie może być naruszeniem etyki sędziowskiej i, gdzie dotyczy, prawa ochrony danych, a więc może skończyć się postępowaniem dyscyplinarnym. Niewiele państw wymaga ujawniania użycia AI; część odsyła do dobrej praktyki CEPEJ.

Opinia wita bezpieczne użycie, jeśli poprawia dostęp do sądu, równość broni, czas i koszt. Ryzyka, które wymienia: stronniczość i zależność, halucynacje, narzędzia wychodzące poza instrukcję i sięgające danych online, oraz nierówność dostępu do narzędzi. Osobno: AI może kształtować orzeczenie nie przez zastąpienie sentencji, lecz przez to, które fakty podświetla, jakie wzorce wskazuje i jaki zakres opcji stawia przed sędzią.

Zasady operacyjne, skrócone do zaleceń z sekcji VII:

- użycie ma być zgodne z prawami konstytucyjnymi i z art. 6 EKPC; orzekanie jest niezbywalne i zostaje wyłączną odpowiedzialnością sędziego; AI może tylko pomagać;
- władza sądownicza, instytucjonalnie i indywidualnie, ma mieć rzeczywistą kontrolę; sędzia zachowuje uznanie, czy i jak narzędzia użyć;
- strategia ma być długoterminowa i finansowana; gdzie trzeba, idzie za nią zmiana ustawy;
- narzędzia wymagają autoryzacji sądownictwa i klasyfikacji: zakazane, wysokiego ryzyka albo niskiego ryzyka; zakazane jest zastępowanie orzekania i używanie narzędzi nieautoryzowanych;
- ocena ryzyka obejmuje skutek pojedynczy i skumulowany, prawa podstawowe, wpływ na orzeczenie, cechy techniczne, ryzyko systemowe, rozliczalność i mitygacje; ta sama funkcja może być niskiego ryzyka w sprawie cywilnej, a wysokiego w rodzinnej albo karnej;
- zabezpieczenia obejmują kontrolę techniczną, prawo zawieszenia albo wycofania narzędzia, oraz **AI Transparency Notice** z listą narzędzi dopuszczonych, ich funkcji i klasy ryzyka;
- szkolenie sędziów jest obowiązkowe, warstwowe i ciągłe, pod nadzorem sądownictwa; obejmuje też referendarzy i asystentów; sędziowie mają umieć rozpoznać pisma i dowody wygenerowane, przerobione albo sfabrykowane przez AI.

Przykłady z sekcji o ryzyku, nie jako zamknięty katalog: narzędzie, które miałoby zastąpić orzeczenie, jest zakazane; publiczne narzędzie researchu o słabej przejrzystości, wysokim ryzyku halucynacji albo z zatrzymywaniem danych wejściowych może być wysokiego ryzyka; szkic korespondencji, anonimizacja orzeczenia albo zamknięte narzędzie researchu na określonej bazie i z niskim ryzykiem błędu są w tekście przykładami niskiego ryzyka. Niskim ryzykiem jest też mechaniczne stwierdzenie wyroku zaocznego, gdy nie złożono obrony i nie ma oceny merytorycznej.

**Źródła:**

- [CCJE — komunikat o 27. plenarnym i opinii nr 29](https://www.coe.int/en/web/ccje/-/the-ccje-holds-its-27th-plenary-meeting-and-adopts-a-new-opinion-on-the-use-of-artificial-intelligence-ai-in-the-judicial-process)
- [CCJE Opinion No. 29 (2026), Strasburg, 25.11.2026](https://rm.coe.int/opinion-no-29-2026-of-the-ccje/48802ef471)
- [CCJE — sprawozdanie z posiedzenia plenarnego](https://rm.coe.int/report-of-the-plenary-meeting/48802f03ea)

### 2.2. Anglia i Walia: zestawienie co najmniej 25 spraw (26 listopada 2026)

**26 listopada 2026** Guardian publikuje dochodzenie Roberta Bootha i Marka Wildinga. Nie jest to nowy wyrok. Jest to zbiorczy rachunek roku: nieujawnione użycie AI dotknęło w 2026 roku co najmniej **25** spraw w Anglii i Walii. Liczbę Guardian przypisuje przeglądowi opublikowanych wyroków, który Bureau of Investigative Journalism przekazało redakcji. Sędziowie w tych sprawach mierzyli się z oświadczeniami świadków pisanymi przez model, z fikcyjnym orzecznictwem i z nieistniejącymi ustawami.

Przykłady, które tekst wymienia, bez dodawania faktów spoza artykułu:

- spór w High Court między prawnikami podatkowymi; sędzia nazwał użycie „generative AI hallucinations” i odwołań do nieistniejących spraw niedopuszczalnym;
- barrister w sporze High Court o **21 mln USD** (16 mln funtów) między dwiema nigeryjskimi spółkami naftowymi oparł argument na orzeczeniu, które miał wydać starszy sędzia, a które w całości wymyślił model; sędzia ostrzegł przed poleganiem na produkcie AI bez weryfikacji;
- policjant w sprawie ciężkiego uszkodzenia ciała wgrał transkrypcję przesłuchań do Copilota i polecił mu napisać oświadczenie ofiary tak, by maksymalizowało karę i było możliwie najbardziej łzawiące; po odsunięciu funkcjonariusza od służby liniowej sąd apelacyjny napisał, że żaden policjant nie powinien w ten sposób przygotowywać jakiegokolwiek oświadczenia świadka;
- sędzia insolvency Mark Mullen ustalił, że młodszy solicitor zbadał zagadnienie prawne chatbotem i przyjął wymyślony cytat z fikcyjnej ustawy; po przejrzeniu logów sędzia nazwał wynik „nonsense” i napisał, że AI potrafi być całkowicie niewiarygodne;
- wcześniej w listopadzie problem doszedł do Crown Prosecution Service: jeden z prawników powołał nieistniejący precedens.

Brett Dixon, prezes Law Society, mówi Guardianowi, że rozwlekłe pisma z komercyjnego AI, zwłaszcza gdy strona działa sama, zjadają czas sędziów. Jego porównanie: z trzech stron prawnika, który używa własnego osądu, robi się 60 stron błądzącego tekstu. Lord Sales, sędzia Sądu Najwyższego, według artykułu „w zeszłym tygodniu” — a więc jeszcze w oknie poprzedniego przeglądu — mówił, że Sąd Najwyższy jest coraz bardziej zaniepokojony i że większym długoterminowym ryzykiem od błędnej odpowiedzi maszyny jest utrata przez ludzi zdolności poznania, że odpowiedź jest błędna. Ten przegląd nie traktuje tej wypowiedzi jako nowego wystąpienia z 26 listopada. Rzecznik Ministerstwa Sprawiedliwości mówi, że resort widzi rosnące użycie AI w sądach i że kroki obejmują dodatkowych sędziów, referendarzy, nowsze systemy prowadzenia spraw i rozprawy zdalne. Artykuł przypomina też październikową rekomendację Civil Justice Council o oświadczeniach świadków. Ta rekomendacja została już opisana wcześniej i tu nie jest powtarzana.

**Źródło:**

- [The Guardian — 26.11.2026](https://www.theguardian.com/technology/2026/nov/26/dozens-of-court-cases-in-england-and-wales-affected-by-undisclosed-ai-use-in-2026)

### 2.3. Niemcy: pisma generowane przez AI w sądach socjalnych (28 listopada 2026)

**28 listopada 2026** Deutsche Welle publikuje tekst Bena Knighta o wzroście skarg, który sądy socjalne wiążą z modelami językowymi. Sądy socjalne przyjmują skargi obywateli bez przymusu zastępstwa. Chodzi najczęściej o sankcje i zwroty zasiłków, składki zdrowotne i podobne świadczenia.

Marcus Howe, sędzia i rzecznik krajowego sądu socjalnego w Berlinie, mówi DW, że jego sąd ma w tym roku o **28%** więcej spraw niż w 2025. Przypisuje wzrost po części AI, a po części zaostrzeniu sankcji wobec zasiłków dla bezrobotnych. Legal Tribune Online, według DW, podaje liczbę postępowań pilnych w ośmiu sądach socjalnych Nadrenii Północnej-Westfalii: z około **1400** w pierwszym kwartale 2025 do **3600** w pierwszym kwartale 2026. Ten przegląd nie czytał samego tekstu LTO. Liczba zostaje liczbą, którą przytacza DW.

Howe mówi, że pismo generowane przez model często widać od razu: inna czcionka, inny układ, w skrajnych przypadkach długość i treść słabo związane ze sprawą. Argumenty bywają poprawne językiem prawniczym i jednocześnie nieistotne dla człowieka, którego sprawa dotyczy. Friedrich-Johannes Graf von Pfeil, prezes sądu socjalnego w Poczdamie, dostał jedną skargę na **800** stron. Sędziowie muszą się do tego odnieść, łącznie z orzeczeniami przywołanymi nietrafnie albo zmyślonymi. Von Pfeil mówi, że sąd nie może streścić tych akt własnym narzędziem AI: narzędzie nie jest wewnętrzne, a w aktach są wrażliwe dokumenty medyczne, które nie mogą trafić na obcy serwer.

Na regularnej konferencji ministrów sprawiedliwości krajów i federacji w tym miesiącu — DW nie podaje dnia — ministrowie uzgodnili grupę roboczą. Część ministrów z CDU chce opłaty za skargi pilne. Christian Heinz, minister sprawiedliwości Hesji, mówi o **15 euro**. Inny pomysł to koszty sądowe przy skargach o niewielkich szansach albo nadużywających postępowania. To nie jest uchwalona opłata. Holger Lange z federalnego działu prawnego VdK jest przeciw: progi sądów socjalnych mają zostać niskie, a remedium widzi w portalach z prostymi pytaniami i limitem długości, nie w „murze wokół sądów”. Howe też mówi, że to jeszcze nie jest sytuacja, która uzasadnia opłaty. Von Pfeil uważa, że opłatę warto sprawdzić, ale liczy się z tym, że wiele osób złoży wniosek o pomoc prawną i koszt wróci do państwa jako biurokracja.

DW sam studzi tezę o bezprecedensowym kryzysie. Zaliczka spraw w sądach socjalnych spadła z ponad **445 tys.** na koniec 2017 roku do **325 tys.** na koniec 2024, zanim chatboty stały się powszechne. Lange dodaje, że wzrost skarg może odsłaniać roszczenia, których ludzie wcześniej nie składali, i że użycie AI nie unieważnia odwołania.

**Źródło:**

- [Deutsche Welle — Ben Knight, 28.11.2026](https://www.dw.com/en/ai-generated-lawsuits-flood-german-courts/a-80076247)

### 2.4. Brazylia: 84% ankietowanych sędziów używa generatywnego AI (30 listopada – 1 grudnia 2026)

**30 listopada 2026**, podczas 20. Krajowego Spotkania Władzy Sądowniczej, Conselho Nacional de Justiça przedstawia drugą edycję badania o użyciu generatywnego AI przez sędziów i urzędników. Komunikat CNJ jest z **1 grudnia 2026**.

W dwa lata odsetek ankietowanych sędziów, którzy używają generatywnego AI w pracy, rośnie z **13,3%** do **84%**. Wśród urzędników z **15,5%** do **80,6%**. W 2024 dominowało użycie sporadyczne. W 2026 **67,1%** sędziów-użytkowników i **62,7%** urzędników-użytkowników sięga po nie często albo zawsze. Próba: **13 986** osób, w tym **1041** z orzecznictwa i **12 945** z obsługi. Pytania dotyczą pracy, nie prywatnego użytkowania.

Wśród urzędników w wieku 60 lat i więcej używa go **62,9%**, a wśród tych do 39 lat **91%**. Ten sam kierunek CNJ podaje dla orzecznictwa, bez osobnego procentu w zdaniu, które tu odczytano. ChatGPT, który w 2024 był narzędziem ponad 90% użytkowników, dzieli teraz pole z Gemini; rośnie też Claude i Copilot. Narzędzia instytucji sądownictwa albo narzędzia dostosowane: **25,2%** sędziów-użytkowników i **12,3%** urzędników-użytkowników, wobec nie więcej niż 2% w pierwszej edycji.

W czynnościach orzeczniczych najczęstsze jest pisanie minut dokumentów: **67,3%** sędziów-użytkowników i **41%** urzędników-użytkowników. Zysk czasu i wydajności widzi **65,4%** sędziów i **51,3%** urzędników. Istotną poprawę końcowego efektu: odpowiednio **42,2%** i **44,6%**. Zawsze sprawdza treść przed użyciem **97,1%** sędziów-użytkowników i **92,5%** urzędników-użytkowników. Ponad **70%** uczestników mówi, że unika wklejania danych wrażliwych albo objętych tajemnicą. Najczęściej nazwany risk to halucynacja, potem wyciek informacji zawodowych. Większość, tak jak w 2024, nie zaznacza użycia AI w wytworzonym dokumencie.

CNJ przypomina własną **Resolução n. 615/2025**: wzmianka w treści orzeczenia jest fakultatywna, ale gdy AI pomaga redagować akt orzeczniczy, wpis w systemie wewnętrznym sądu jest obowiązkowy. To nie jest nowa uchwała z tego tygodnia. Conselheiro Rodrigo Badaró, przewodniczący Krajowego Komitetu AI Sądownictwa, mówi też o istniejącej nocie technicznej dotyczącej prompt injection. Ten przegląd jej nie datuje na ten tydzień i nie przytacza treści instrukcji. Ponad **90%** uczestników chce szkolenia. Szkolenie ma już za sobą **71,4%** sędziów. Badaró podaje skalę sądownictwa, na której te narzędzia pracują: ponad **75 mln** postępowań.

**Źródło:**

- [Portal CNJ — 1.12.2026, badanie przedstawione 30.11.2026](https://www.cnj.jus.br/em-dois-anos-ia-generativa-integra-rotina-de-trabalho-de-84-de-magistrados-consultados-pelo-cnj/)

### 2.5. Stany Zjednoczone, Illinois: komitet sądu najwyższego i zakaz AI w trakcie mowy

**24 listopada 2026** Sąd Najwyższy Illinois ogłasza stały **Supreme Court Committee on Artificial Intelligence**. Poranny przegląd z 25 listopada tego komunikatu nie ma. Komitet ma badać bezpieczne i skuteczne użycie AI w sądownictwie, ryzyka prywatności, poufności, cyberbezpieczeństwa i zgodności z aktami, oraz sposoby uproszczenia administracji bez utraty trafności, bezstronności i niezależności sędziowskiej. Ma rekomendować szkolenia, nadzór i zasady oraz składać sądowi regularne sprawozdania. Obsługę daje Administrative Office of the Illinois Courts. Skład: **18** członków powoływanych przez sąd, z możliwością ponownego powołania na kadencje trzyletnie. Przewodniczący: sędzia Jeffrey A. Goffinet (w stanie spoczynku), wcześniej współprzewodniczący AI Task Force tego sądu. Zastępczyni: sędzia Sara D. Smith z Trzeciego Okręgu, hrabstwo Madison. Kadencje członków kończą się 31 grudnia 2027, 2028 albo 2029.

**30 listopada 2026** sędzia Nancy J. Rosenstengel z Sądu Dystryktowego USA dla Południowego Dystryktu Illinois wydaje memorandum i zarządzenie w sprawie **Darren Huffman v. United States Steel Corporation**, nr **3:22-CV-2029-NJR**. Oddala powództwo na wniosek strony pozwanej o summary judgment i zamyka sprawę. Meritum dotyczy zarzutów dyskryminacji ze względu na niepełnosprawność i retorsji. Ten przegląd nie streszcza historii medycznej ani przebiegu zatrudnienia.

Część o AI dotyczy rozprawy z **12 listopada 2026**, a więc z poprzedniego okna. Nowy jest tekst zarządzenia i zmiana reguł gabinetu. Sędzia opisuje, że pełnomocnik powoda przy niemal każdym pytaniu pisał na telefonie, czekał 20–30 sekund i czytał odpowiedź z ekranu. Zapytany, czy używa AI, potwierdził. Sędzia poleciła mu argumentować samemu. W zarządzeniu jest jego odpowiedź: system z AI miał ściągać akta i bez tego byłby w argumentacji ograniczony. Sędzia pisze, że mimo upomnienia pełnomocnik najpewniej używał AI do końca posiedzenia. Nie traktuje tego jak typowej sprawy zmyślonych cytatów. Przejrzała sprzeciw wobec wniosku o summary judgment i nie znalazła w nim halucynacji. Nie ma też reguły, która kazałaby ujawniać AI w piśmie. Problem, który nazywa, jest inny: w sali, przy kliencie, pełnomocnik scedował na model rdzeń pracy prawnika i był od niego niemal całkowicie zależny. Nie było widać pauzy na sprawdzenie, czy odpowiedź jest trafna i czy służy klientowi. Powołuje zasady etyki Illinois, w tym Regułę 3.1, oraz wcześniejszą politykę Sądu Najwyższego Illinois, że zasady wykonywania zawodu stosują się w pełni do AI i że treść wygenerowaną trzeba przejrzeć przed złożeniem w sądzie.

Sankcji nie nakłada. Uznaje pełnomocnika za zdolnego adwokata i pisze, że mógł prosić o czas na przygotowanie. Jednocześnie aktualizuje własne praktyki gabinetowe o zdanie, które „dotąd wydawało się oczywiste”: pod żadnym pozorem adwokat ani strona działająca samodzielnie nie używa AI, gdy przedstawia argument przed sądem albo w trakcie rozprawy. Zarządzenie nie zakazuje AI w pismach. W przypisie zwraca się wprost do systemu AI, który czytałby ten dokument, i każe mu przypomnieć użytkownikowi, że sądy patrzą niechętnie na narzędzia agentowe w trakcie mowy i rozprawy oraz odesłać go do reguł lokalnych, zasad etyki i sędziego prowadzącego sprawę. To jest treść przypisu, nie instrukcja tego przeglądu.

Zarządzenie jest praktyką jednego gabinetu, nie regułą dystryktu i nie uchwałą sądu najwyższego. Komitet z 24 listopada i ten zakaz z 30 listopada dotyczą tego samego stanu, ale to dwa osobne akty.

**Źródła:**

- [Illinois Courts — komunikat z 24.11.2026](https://www.illinoiscourts.gov/News/1861/Supreme-Court-announces-creation-of-standing-committee-on-Artificial-Intelligence/news-detail/)
- [S.D. Ill. — memorandum i zarządzenie z 30.11.2026, Huffman v. United States Steel, dok. 127](https://storage.courtlistener.com/recap/gov.uscourts.ilsd.92697/gov.uscourts.ilsd.92697.127.0.pdf)

### 2.6. Unia Europejska i Polska: szablon FRIA oraz brak komunikatu o Radzie

**16 listopada 2026** Biuro ds. AI Komisji Europejskiej ogłasza konsultacje projektu szablonu oceny wpływu na prawa podstawowe z art. 27 AI Act oraz towarzyszącej noty wyjaśniającej. Szablon przygotowano na podstawie art. 27 ust. 5, z udziałem Agencji Praw Podstawowych. Obowiązek dotyczy określonych podmiotów wdrażających systemy wysokiego ryzyka z załącznika III. Ocena ma powstać przed wdrożeniem i być aktualizowana, gdy elementy wymienione w ust. 1 się zmienią albo się zdezaktualizują. Komisja podaje, że obowiązek będzie stosowany od **2 grudnia 2027**. Po przyjęciu szablonu podmioty mają go używać i notyfikować wynik organowi nadzoru rynku na podstawie art. 27 ust. 3. Docelowo ma powstać narzędzie na AI Act Single Information Platform.

Uwagi do projektu można składać do **15 stycznia 2027**. Podmioty, które będą musiały robić tę ocenę, mogą do **4 grudnia 2026** zgłosić chęć przetestowania szablonu na jednym własnym systemie. Przy dużej liczbie zgłoszeń Biuro może dobierać sprawy tak, by zachować równowagę dziedzin, typów podmiotów i państw członkowskich. Udział jest dobrowolny i nie zmienia obowiązków z AI Act. Dwa poranne przeglądy, z 18 i z 25 listopada, tego ogłoszenia nie odnotowały. Wchodzi tutaj, bo termin testów wypada dwa dni po dacie tego dokumentu.

Na **2 grudnia 2026** strona „Informacje bieżące” Komisji Rozwoju i Bezpieczeństwa Sztucznej Inteligencji nadal nie zawiera komunikatu o powołaniu Społecznej Rady do spraw Sztucznej Inteligencji. Widać na niej zamknięty nabór z terminem 16 listopada oraz odnośnik do konsultacji szablonu. Polska nota nie ma w odczytanym tekście własnej daty publikacji. Powtarza terminy 15 stycznia 2027 i 4 grudnia 2026 oraz mówi, że udział polskich podmiotów ma znaczenie dla kształtu szablonu. Formularze elektroniczne skarg i wniosków o opinię indywidualną, też widoczne na tej liście, zostały zapowiedziane przy pierwszym posiedzeniu Komisji na **29 października 2026**. Nie są wydarzeniem tego tygodnia. Mechaniki naboru do Rady z wcześniejszych przeglądów ten dokument nie powtarza.

**Źródła:**

- [Komisja Europejska — konsultacje szablonu FRIA, publikacja 16.11.2026](https://digital-strategy.ec.europa.eu/en/news/commission-seeks-feedback-draft-template-fundamental-rights-impact-assessment-under-ai-act)
- [KRiBSI — nota o konsultacjach szablonu](https://www.gov.pl/web/kribsi/komisja-europejska-zaprasza-do-konsultacji-projektu-szablonu-oceny-wplywu-systemow-ai-na-prawa-podstawowe)
- [KRiBSI — Informacje bieżące, odczyt 2.12.2026](https://www.gov.pl/web/kribsi/informacje-biezace)
- [KRiBSI — pierwsze posiedzenie, formularze zapowiedziane na 29.10.2026](https://www.gov.pl/web/kribsi/pierwsze-posiedzenie-komisji-rozwoju-i-bezpieczenstwa-sztucznej-inteligencji)
