# Tygodniowy przegląd AI — 16 grudnia 2026

**Okres objęty podsumowaniem:** 9–16 grudnia 2026
**Data publikacji podsumowania:** 16 grudnia 2026
**Repozytorium:** AI Observatory

Dokument zbiera najważniejsze wydarzenia ze świata sztucznej inteligencji z ostatniego tygodnia. Część pierwsza obejmuje przełomy technologiczne i nowe modele o istotnym znaczeniu. Część druga koncentruje się na zastosowaniach AI w prawie i wymiarze sprawiedliwości — zwłaszcza w sądach oraz rozwiązaniach w różnych krajach. Przy każdej informacji podano linki źródłowe do weryfikacji.

Poprzedni opublikowany przegląd zamyka okno **2–9 grudnia 2026**. Niniejszy dokument go nie powtarza. Nie opisuje od nowa MiniMax M4, Qwen4-35B-A3B, Gemini 4 Live i Live Translate, MedGemmy 2, Crashtrala, Molmo 3, SPECTER3, Nano Banana 3, wpisu OpenAI z AWS re:Invent, wytycznych Nowego Meksyku, komunikatu CEPEJ o dowodach i deepfake’ach, noty UIHJ o wytycznych egzekucyjnych ani wywiadu z prof. Jackiem Gołaczyńskim o planach Ministerstwa Sprawiedliwości.

Liczby benchmarków podane niżej, o ile nie zaznaczono inaczej, pochodzą od vendora: z wpisu premierowego, karty modelu, dokumentacji API albo komunikatu odczytanego 16 grudnia 2026. Niezależna replikacja w momencie publikacji tego przeglądu na ogół jeszcze nie istnieje. Wyników z różnych laboratoriów nie należy składać w jeden ranking: konfiguracje, daty pomiaru, wysiłek rozumowania i harnessy się nie pokrywają. Tam, gdzie wpis jednego laboratorium podaje wynik cudzego modelu, jest to pomiar albo cytat autora wpisu.

Katalogi premii z tego tygodnia wymieniają też mniejsze wydania wideo, muzyki i modeli 3D (m.in. PixVerse V7, Kling 4.5 Preview, Suno v6.1, SenseNova 6.9 Flash, Seed3D 3.0). Ich wpisów pierwotnych ten przegląd nie czytał i nie traktuje ich jako wydarzeń o istotnym znaczeniu.

---

## 1. Ogólne przełomy i nowe modele AI o istotnym znaczeniu

Największa premiera tygodnia to **GPT-6.3 Astra** (OpenAI, 11 grudnia). Obok niej powstaje wyraźna klasa modeli decyzyjnych: **Gemini Decision 2** i otwarty **Nemotron 3.5 Decision** (oba 15 grudnia). DeepSeek 14 grudnia wydaje **V4.1-Flash-1214** z wagami MIT. Po stronie nauki **AlphaFold Kinome** (10 grudnia) publikuje ponad 150 mln przewidywań sygnalizacji kinaz. Google dodaje transkrypcję (**Gemini Transcribe 1** i **Live 1**, 10 grudnia) oraz muzykę studyjną (**Lyria 4**, 15 grudnia). Z Europy Aleph Alpha 12 grudnia otwiera badawczy **Bienenelfe-Mini**.

### 1.1. OpenAI: GPT-6.3 Astra (11 grudnia 2026)

Wpis „Introducing GPT-6.3 Astra” nie drukuje dnia w nagłówku odczytanym 16 grudnia. Kartę systemową na Deployment Safety Hub datowano **11 grudnia 2026**, i tę datę przyjmuje ten przegląd. Identyfikator API: `gpt-6.3-astra`. OpenAI nazywa model nową flagą do najtrudniejszej pracy: kod, projektowanie wizualne i praca zawodowa. Ma być szybszym współpracownikiem niż GPT-6.2 Astra i pierwszym Astrą, która bezpośrednio odbiera ruch i dźwięk, a nie tylko transkrypt albo klatki.

Dokumentacja modelu, odczytana tego samego dnia, podaje okno **1 050 000** tokenów, maksymalnie **922 000** tokenów wejścia i **128 000** tokenów wyjścia oraz odcięcie wiedzy **18 maja 2026**. Modalności wejścia na tej stronie to tekst, obraz i audio. Rozumienie wideo jest tam narzędziem Responses API („Video understanding”), a nie trzecią modalnością w tabeli wejścia. Wpis premierowy opisuje percepcję dźwięku i wideo jako tokeny modelu: ton głosu, dźwięki tła, ruch zbyt drobny dla klatek oraz zbieżność dźwięku z obrazem, a także wspólne kodowanie klatek, które ma zużywać mniej tokenów niż obróbka każdej klatki osobno. Ten przegląd nie zrówna tych dwóch opisów w jedno zdanie o „natywnym wideo w API”.

Ceny w dokumentacji, za 1 mln tokenów, przy kontekście standardowym: wejście **8 USD**, wejście z cache **0,40 USD**, zapis cache na 30 minut **10 USD** (na 12 godzin **20 USD**), wyjście **40 USD**. Powyżej **272 000** tokenów wejścia cała prośba przechodzi na stawki długiego kontekstu: wejście **16 USD**, cache **0,80 USD**, wyjście **60 USD**, zapis cache **20 USD** (30 minut) albo **40 USD** (12 godzin). Batch kosztuje połowę stawki Standard, tryb Fast dwa razy tyle przy tej samej długości kontekstu. Wpis mówi, że stawki bazowe są bez zmian wobec GPT-6.2 Astra i że w API przyspieszono obsługę trybu standardowego i Fast o **25%**. W ChatGPT limit użycia dla Plus, Pro i Business ma być **trzy razy** wyższy niż przy GPT-6.2 Astra. Rollout: ChatGPT i Codex dla Plus, Pro, Business, Edu i Enterprise oraz API. Tryb persistentny włącza się w ustawieniach Codex; w Responses API pomija się stały poziom wysiłku.

Tabela z wpisu, z kosztem na zadanie podanym przez OpenAI obok wyniku. To pomiar autora wpisu, nie wspólny harness z tabelami Anthropic albo Google:

| Benchmark | GPT-6.3 Astra | Claude Opus 5.5 | Claude Fable 5.2 | Gemini 4 Neon |
| --- | --- | --- | --- | --- |
| Vals Index v2.3 | 71,7% / 15,94 USD | 68,6% / 24,93 USD | 70,4% / 17,93 USD | 69,8% / 7,36 USD |
| AA Intelligence Index v5.0.2 | 64,0 / 6,13 USD | 59,1 / 10,04 USD | 64,8 / 26,54 USD | 61,5 / 6,44 USD |
| Terminal-Bench 4.1 | 67,3% / 4,40 USD | 65,8% / 14,30 USD | 65,8% / 49,98 USD | 61,2% / 5,82 USD |
| FrontierCode-AA 2.0 | 48,4% / 7,78 USD | 46,9% / 13,46 USD | 48,8% / 43,37 USD | 44,4% / 8,65 USD |
| Vals Code Migration v1.1 | 89,6% / 46,77 USD | 80,5% / 72,30 USD | 85,8% / 68,68 USD | 75,8% / 18,09 USD |
| Terminal-Bench-Science 0.1 | 78,9% / 10,28 USD | 63,3% / 23,21 USD | 74,6% | 70,5% |
| Harvey Legal Agent Benchmark-AA v1.1 | 17,5% / 13,22 USD | 4,2% / 17,93 USD | 7,2% / 39,84 USD | 5,8% / 7,57 USD |
| Julius DeepFinance | 64,7% / 5,99 USD | 54,8% / 8,63 USD | 62,0% / 37,77 USD | — |
| Data Science (wewnętrzny) | 51,0% / 13,83 USD | 38,9% / 15,74 USD | 43,5% / 42,31 USD | 45,7% / 5,24 USD |

Osobne zdanie wpisu, bez nowych liczb w tabeli: przy wysiłku średnim, który OpenAI nazywa typowym ustawieniem dnia codziennego, model ma mieć najwyższe wyniki i najniższy koszt na zadanie na kluczowych benchmarkach. Wewnętrzne porównanie front-endu: na **855** promptach stron recenzenci woleli strony GPT-6.3 Astra od GPT-6.2 Astra w blisko czterech na pięć porównań.

Tryb persistentny ma dawać więcej czasu niż maksymalny wysiłek, czasem ponad dobę na jedną prośbę. Na wewnętrznym zbiorze trudnych problemów matematycznych, otwartych w chwili postawienia, wynik przy limicie do **24 godzin** to **78,5%** wobec **67,3%** przy maksymalnym wysiłku. Na wewnętrznym KernelGen 1P (jądra na własny sprzęt AI) **76,5%** wobec **60,8%**. To ewaluacje OpenAI.

Wpis mówi, że model zasili też **Astra for Law** — produkt z września, którego premiera nie należy do tego okna — instrukcjami i wyszukiwaniem pod orzecznictwo, pisma i research. Zdanie jest w czasie przyszłym. Nie jest ogłoszeniem nowej wersji tego produktu.

Karta systemowa z 11 grudnia utrzymuje te same progi Preparedness co GPT-6.2 Astra: **Critical** dla cyberbezpieczeństwa oraz **High** dla zdolności biologicznych i chemicznych i dla samodoskonalenia. Wpis dodaje, że kontrole bezpieczeństwa oglądają transkrypty nagrań i wybrane klatki pod ryzyka biologiczne i cybernetyczne, oraz że na części ocen model częściej niż poprzednik szedł dalej po ostrzeżeniu albo poza to, o co prosił użytkownik; regresje miały dotyczyć głównie zachowań o niższej wadze. Karta zapowiada ostrzejsze domyślne ograniczenia pomocy cybernetycznej o wyższym ryzyku. Ten przegląd nie przepisuje scenariuszy ani wyników ocen ofensywnych.

**Źródła:**

- [OpenAI — Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)
- [OpenAI API — GPT-6.3 Astra](https://developers.openai.com/api/docs/models/gpt-6.3-astra)
- [OpenAI — karta systemowa GPT-6.3 Astra, 11.12.2026](https://deploymentsafety.openai.com/gpt-6-3-astra)

### 1.2. Modele decyzyjne: Gemini Decision 2 i Nemotron 3.5 Decision (15 grudnia 2026)

Oba modele nie piszą odpowiedzi słowo po słowie. Dostają materiał, pytanie i zamkniętą listę opcji, a zwracają prawdopodobieństwa.

**Gemini Decision 2** (wpis Google z 15 grudnia) przyjmuje tekst, obrazy, audio, wideo i PDF. Identyfikator: `gemini-decision-2`. Cena bez zmian wobec Decision 1: **0,10 USD** za 1 mln tokenów wejścia i **0 USD** za wyjście. Wspólne wejście jest rozliczane raz na prośbę, niezależnie od liczby pytań. Jest próg bezpłatny w Google AI Studio do prototypów. Dostęp: Decisions API w AI Studio oraz publiczny podgląd w Gemini for business. Wpis mówi, że od uruchomienia Decisions API w poprzednim miesiącu zespoły Google i zewnętrzni deweloperzy zlecili przez API ponad **30 mld** decyzji.

Na Artificial Analysis Decision Index model ma **79** punktów i według wpisu remisuje na szczycie; zajawka mówi o wzroście o **13** punktów. Opóźnienie end-to-end API: **120–170 ms**. Największe zyski wpis lokuje w rozumowaniu wieloetapowym, ewaluacji długiego kontekstu **256 tys.** tokenów, ocenie rubrykowej, wielojęzyczności i zadaniach multimodalnych. Typy pytań w przykładzie kodu: `noul` (tak/nie), `choice` i `score`. Zastosowania nazwane u Google: sygnały jakości rekomendacji YouTube oraz wybór ofert w Zakupach Google. To opisy produktu, nie publiczny benchmark.

**NVIDIA Nemotron 3.5 Decision** (wpis z 15 grudnia) to otwarty, dostrajalny model **8 mld** parametrów. Stan i pytanie mogą być tekstem albo JSON-em; wpis nie opisuje natywnego audio ani wideo. Dwa tryby: szybki (stan czytany raz, wiele pytań w tym samym przebiegu) i dokładny (stan czytany razem z każdym pytaniem). Wagi na Hugging Face w NVFP4 (rekomendowane) i BF16. Hosting nazwany we wpisie: OpenRouter, BLACKBOX.AI, Amazon SageMaker JumpStart, Google Cloud, Microsoft Foundry oraz m.in. Baseten, Crusoe, DeepInfra, GMI Cloud i Lambda; lokalnie vLLM, SGLang albo llama.cpp; także NIM.

Na Decision Index mediana opóźnienia to około **18 ms** na decyzję na jednym NVIDIA RTX PRO 6000 — według NVIDII najszybciej wśród modeli o 5–10 mld parametrów. Wpis przywołuje też niezależny benchmark local.ai od EXO Labs na DGX Spark i mówi, że model leży na granicy szybkości i trafności; wykresu nie przepisano. Cytaty klientów są ich pomiarami: Harvey, na kontrolach bezpieczeństwa prawnych, miał „najmniej fałszywych alarmów spośród porównywanych modeli”; SAP na **4 062** decyzjach w workflow faktur, przy regule biznesowej w prompcie, **98,7%** trafnych odpowiedzi i niemal **100%** wykrytych duplikatów; Docusign po krótkim LoRA podniósł F1 klasyfikacji dokumentów z około **66%** do **82%**, a na osobnym zadaniu prawnym zgodność z ocenami referencyjnymi z około **93%** do **94%** po około trzech godzinach na jednym GPU. Scenariuszy ataków ten przegląd nie opisuje.

**Źródła:**

- [Google — Gemini Decision 2, 15.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- [NVIDIA — Nemotron 3.5 Decision, 15.12.2026](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/)

### 1.3. DeepSeek: V4.1-Flash-1214 (14 grudnia 2026)

Changelog API nie drukuje godziny. Ogłasza model jako żywy w serwisie web, aplikacji i API; „wywołania API pozostają bez zmian”. Wagi: [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214), licencja **MIT** na karcie odczytanej 16 grudnia. Strona Hugging Face podaje rozmiar **763 mld** parametrów. Zalecane próbkowanie na karcie: temperatura **1,0**, top-p **1,0**, okno **1 mln** tokenów, `max_tokens` co najmniej **256 tys.**

Karta mówi, że przy porównywalnej długości wyjścia równoległe wywołania narzędzi skracają czas całego zadania. Na benchmarkach agentów kodujących model mierzono harnessem Claude Code. Tabela karty, jako pomiar DeepSeek, nie jako wspólny ranking z tabelą OpenAI z punktu 1.1:

| Benchmark | V4.1-Flash-1214 | V4.1-Flash-1017 |
| --- | --- | --- |
| Terminal-Bench 4.1 | 61,1 | 39,2 |
| Terminal-Bench-Science 0.1 | 46,5 | 11,3 |
| SWE-sweep | 13,1 | 4,9 |
| OSWorld V2.1 | 83,3* | 74,9* |
| THU-ResearchMath | 65,7 | 42,7 |

Gwiazdka przy OSWorld, według przypisu karty, oznacza oficjalny podzbiór offline: **82** zadania bez internetu. Wyniki bez gwiazdki na tym wierszu karta przypisuje oficjalnym raportom innych modeli, nie własnemu przebiegowi. THU-ResearchMath to prywatny zbiór Uniwersytetu Tsinghua: **65** zadań. Kolumny cudzych modeli z tej samej tabeli ten przegląd pomija, żeby nie złożyć ich z liczbami z wpisu GPT-6.3 Astra.

Changelog opisuje też lepszy długi horyzont obsługi komputera: przy odpowiednich uprawnieniach i jasnych instrukcjach model ma czytać ekran i wykonywać zadania w tle. Kroków konfiguracji tu nie ma. Osobno DeepSeek pisze o dwóch wewnętrznych benchmarkach pod trening własny, Internal-RSI-Infra-Bench i Internal-Ascend-Kernel-Bench. Wykresów z tymi wynikami nie przepisano.

**Źródła:**

- [DeepSeek API — changelog 1214](https://api-docs.deepseek.com/news/news261214/)
- [Hugging Face — DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)

### 1.4. Google DeepMind i EMBL-EBI: AlphaFold Kinome (10 grudnia 2026)

Wpis z 10 grudnia wprowadza model biologii molekularnej zbudowany na AlphaFold 3. Przewiduje, która kinaza dołącza grupę fosforanową do danego białka, razem z kinazą, białkiem w pełnej długości i kofaktorami w przestrzeni 3D. DeepMind pisze, że dla ponad **95%** znanych miejsc fosforylacji nadal nie wiadomo, która kinaza przełącza sygnał, bo sam kształt statyczny tego nie pokazuje.

Z EMBL-EBI laboratorium oddaje do AlphaFold Database ponad **150 mln** przewidywań dla człowieka i pięciu organizmów modelowych: myszy, muszki owocowej, nicienia, drożdży pączkujących i drożdży rozszczepkowych. Dostęp bez opłaty do badań niekomercyjnych. Osobno jest umiejętność AlphaFold Kinome dla Google Antigravity.

Na niewidzianych miejscach człowieka, wobec wszystkich **372** aktywnych ludzkich kinaz serynowo-treoninowych, znana kinaza wypada według wpisu typowo w pierwszej **12** przewidywań, wobec pierwszej **33** przy przesiewie peptydowym. Dwa wskaźniki zaufania: prawdopodobieństwo pary kinaza–miejsce oraz site trust score w pięciu progach. Cztery wyższe progi obejmują około **80%** skatalogowanych miejsc człowieka. W progu Very High mediana rangi prawdziwej kinazy to **5**. Na progu Very Low model ma wstrzymywać się od wskazania. Na drożdżach rozszczepkowych, bez przykładów treningowych z tego gatunku, mediana rangi to **4** na **109** aktywnych kinaz.

Sprawdzenie w żywych komórkach: laboratorium sir Paula Nurse’a w Francis Crick Institute wyłączało na żądanie kinazę podziału Ark1. W ciągu minut nowo przewidziane cele traciły znaczniki fosforanowe, w tym białka wcześniej niepowiązane, przy separacji chromosomów i obróbce RNA w jądrze. To wynik opisany przez DeepMind, nie niezależna publikacja przeczytana osobno.

**Źródła:**

- [Google DeepMind — AlphaFold Kinome, 10.12.2026](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)
- [EMBL — zapowiedź integracji danych kinaz, 10.12.2026](https://www.embl.org/news/science-technology/alphafold-database-to-integrate-kinase-data/)

### 1.5. Google: Gemini Transcribe 1 i Gemini Transcribe Live 1 (10 grudnia 2026)

Wpis z 10 grudnia. To pierwsze modele Gemini Audio w nowym nazewnictwie, nie nowy model językowy Gemini 4. Oba pozwalają dodać do **1 000** terminów własnego słownika.

- **Gemini Transcribe Live 1:** strumień na żywo, **88** języków, głosowi agenci i połączenia telefoniczne 8 kHz.
- **Gemini Transcribe 1:** nagrania do **8 godzin**, znaczniki czasu na poziomie słowa, do **8** mówców na nagraniach poniżej **15 minut**, **93** języki. Przetwarzanie nagrań ma być około **30%** szybsze niż przy Gemini 3.5 Transcribe.

Liczby z wpisu, jako pomiar Google: na Voice Arena Live 1 jest pierwsze w strumieniu pod word error rate i trafność encji oraz trzecie na nagraniach gotowych. Na Artificial Analysis Live 1 ma **2,6%** WER w strumieniu (trzecie miejsce łącznie), a Transcribe 1 **2,2%** WER poza strumieniem, w dół z **2,6%** u poprzednika. Na FLEURS oba modele mają niskie WER na 25 dużych językach, z czego **19** poniżej **5%** WER/CER. Zwracają też etykietę języka nagrania.

Dostęp od 10 grudnia: Gemini API i AI Studio; w Gemini for business ogólna dostępność przez API i konsolę; w aplikacji Gemini i na YouTube automatyczne napisy wszystkich filmów, w tym Shorts; Chrome i Antigravity w toku. Integracje nazwane we wpisie: Pipecat, Agora, LiveKit i Stream. Ceny wpis nie podaje.

**Źródła:**

- [Google — Gemini Transcribe 1, 10.12.2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)

### 1.6. Google DeepMind: Lyria 4 (15 grudnia 2026)

Wpis z 15 grudnia opisuje model muzyki jako współpracę w studiu, nie jednorazowy klip z promptu. Przed wygenerowaniem dźwięku model układa plan utworu ze znacznikami czasu: sekcje, BPM, instrumenty, styl i tekst, dla długości od **45 sekund** do **pięciu minut**. Można oprzeć aranżację na własnym nagraniu, poprawić wybrane okno, podmienić ścieżkę instrumentu albo przerzucić utwór w inny gatunek. Dźwięk **48 kHz**. Tłumaczenie tekstu z zachowaniem barwy, melodii i rytmu: angielski, hiszpański, francuski, włoski, portugalski i japoński.

Dostęp: Google Flow Music od dnia wpisu; Gemini API, AI Studio (Music Playground) i prywatny podgląd API w Gemini for business; wczesny podgląd w aplikacji Gemini dla uprawnionych subskrybentów Google AI Ultra, z szerszym dostępem i edycją zapowiedzianymi na kolejne miesiące; YouTube Dream Track w Shorts w toku, Studio później. Na API wolno wgrywać nagrania instrumentalne. Wgrywanie wokalu zależy od produktu i regionu i na API w dniu wpisu nie jest dozwolone. Prompt z nazwiskiem artysty ma być czytany jako szeroka inspiracja; na API część promptów z nazwami artystów albo utworów jest blokowana.

Każdy wygenerowany albo edytowany ślad ma niewidoczny znak wodny SynthID, sprawdzalny w aplikacji Gemini albo w portalu detekcji. Wpis sam wymienia ograniczenia: bardzo krótkie poprawki w gęstym miksie, drobne korekty miksu, złożone zmiany metrum i wymowa w części języków.

**Źródła:**

- [Google DeepMind — Lyria 4, 15.12.2026](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

### 1.7. Aleph Alpha: Bienenelfe-Mini (12 grudnia 2026)

Karta Hugging Face datuje wydanie na **12 grudnia 2026**. To najmniejszy model rodziny Bienenelfe: angielsko-niemiecki MoE, **11,9 mld** parametrów łącznie (**11 924 513 024**) i **0,65 mld** aktywnych na token (**645 767 424**). Licencja wag i plików konfiguracji w tym repozytorium: **Apache 2.0**. Licencja nie obejmuje kodu, architektury, ustawień parametrów ani metody treningu. Kontekst natywny **262 144** tokeny, ekstrapolacja do **1 048 576**; przy zadaniach złożonych karta zaleca nie przekraczać 262 144. Odcięcie wiedzy implicytnej: **18 czerwca 2026** dla angielskiego i niemieckiego. Wagi FP8 około **12,2 GB** (jeden GPU z natywnym FP8), BF16 około **23,8 GB** (jeden A100).

Karta publikuje etapy: baza, SFT i RL, oraz wariant GGUF. Model ma służyć badaniom nad MoE na budżecie akademickim. Zdanie karty: nie zgłasza pretensji do granicy możliwości, nie zastępuje Bienenelfe 1.1 i nie jest przeznaczony do wbudowania w systemy AI, do produkcji ani do innego wdrożenia. Raport techniczny w abstrakcie mówi, że po przedtreningu i po post-treningu model ma najwyższy wskaźnik Overall wśród ocenionych modeli MoE i gęstych o zbliżonym rozmiarze. Siatki liczb z karty ten przegląd nie przepisuje: średnie Aleph Alpha liczą angielski i niemiecki po równo i nie są indeksem innych laboratoriów.

**Źródła:**

- [Aleph Alpha — wpis na blogu, 12.12.2026](https://aleph-alpha.com/en/blog/bienenelfe-mini/)
- [Hugging Face — Aleph-Alpha/Bienenelfe-Mini](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini)
- [Raport techniczny (PDF)](https://aleph-alpha.com/downloads/bienenelfe_mini_-_tech_report.pdf)

### 1.8. Krócej: ZAYA1.5-8B-Diffusion i modele Grafany (10 grudnia 2026)

**ZAYA1.5-8B-Diffusion** (Zyphra, wpis z 10 grudnia) to otwarty model językowy pod kod i pracę agentów, licencja Apache 2.0, ze wsparciem vLLM od dnia wydania. Jedne wagi mają **8,8 mld** parametrów łącznie i **1,3 mld** aktywnych. Ten sam przebieg najpierw szkicuje blok tokenów dyfuzją maskowaną, potem weryfikuje go autoregresyjnie, więc rozkład wyjścia ma zostać ten sam, a dekodowanie ma być do **2,1 raza** szybsze niż sam przebieg autoregresyjny. Wpis podaje **61,1%** na SWE-bench Verified i średnią **49,5%** na 16 ewaluacjach kodu, agentów i rozumowania, na poziomie Nemotron 3.5 Lightning przy mniej niż jednej trzeciej rozmiaru. Na jednym B200: około **1 200** tokenów na sekundę dla jednej prośby i ponad **25 000** tokenów dekodowania na sekundę przy 128 równoległych prośbach. To liczby Zyphry.

Tego samego dnia Grafana ogłasza dwa modele wyspecjalizowane. **O11y-1 Flash** jest dostrojonym Qwen3.8-27B na **11 976** turach asystenta z sesji Grafany, pod pulpity, zapytania i incydenty na własnej infrastrukturze; wagi BF16 i FP8, Apache 2.0. **Gavel-1** czyta rozmowę agenta i szacuje, czy agent zrobił to, o co prosił użytkownik. Największy wariant, dostrojony z Decider 1.3, jest w prywatnym podglądzie w Grafana Cloud. Mniejsze Gavel-1 Flash i Gavel-1 Nano są otwartowagowe. Komunikat nie podaje ich licencji w zdaniu o O11y; osobne zdanie o Apache 2.0 dotyczy pobrania O11y-1 Flash.

**Źródła:**

- [Zyphra — ZAYA1.5-8B-Diffusion, 10.12.2026](https://www.zyphra.com/our-work/zaya1.5-8b-diffusion)
- [Grafana Labs — komunikat, 10.12.2026](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)

---

## 2. Zastosowania AI w prawie i wymiarze sprawiedliwości

Tydzień należy do sądów, nie do nowych ustaw o modelach. Sąd Apelacyjny Anglii i Walii oddala apelację Getty w sprawie wag Stable Diffusion. Władza sądownicza Anglii i Walii wydaje niewiążące wskazówki dla osób bez pełnomocnika. Malezja wpuszcza AI do pism procesowych pod twardym obowiązkiem weryfikacji. We Włoszech sekcja dyscyplinarna CSM wymierza naganę sędzi sądu apelacyjnego w Turynie; relacje różnią się co do tego, który zarzut upadł. Delhi High Court wstrzymuje sprawę, w której postanowienie sądu sesyjnego zawierało niewypełniony placeholder, i nie rozstrzyga jeszcze, czy powstał on z AI. Osobno Kalifornia porządkuje przygotowania pod ustawy o bezpieczeństwie modeli, a polski komunikat z 15 grudnia przypomina konsultacje wytycznych do zakazów z AI Act, otwarte 2 grudnia.

### 2.1. Anglia i Walia: Getty Images przeciwko Stability AI, [2026] EWCA Civ 1599 (10 grudnia 2026)

Wyrok Sądu Apelacyjnego (Izba Cywilna) wydano zdalnie **10 grudnia 2026 o 10.30**, przez e-mail do stron i publikację w National Archives. Sprawa **CA-2026-000007**, z wyroku Mrs Justice Joanny Smith [2025] EWHC 2862 (Ch). Skład: Lord Justice Moylan, Lord Justice Arnold (uzasadnienie) i Lord Justice Meade. Meade i Moylan przyłączają się do konkluzji. Rozprawa: **11–12 listopada 2026**. Interwenient po stronie Getty: BPI. Pozwolenie do apelacji od ograniczonych ustaleń o znakach towarowych odmówili i sędzia, i Lord Justice Arnold; ta część nie jest przedmiotem wyroku apelacyjnego.

Getty zarzuca wtórne naruszenie praw autorskich do zdjęć przez przywóz wag Stable Diffusion do Wielkiej Brytanii i obrót nimi w Wielkiej Brytanii (sekcje 22 i 23 Copyright, Designs and Patents Act 1988). Trening odbył się poza Zjednoczonym Królestwem, głównie w USA. Getty przyjmuje, że wagi nie zawierają kopii całości ani istotnej części żadnego z utworów. Nie jest to sprawa o „zapamiętanie” utworów przez model. Arnold podkreśla, że inne roszczenia na innym stanie faktycznym mogą skończyć się inaczej, oraz że sąd stosuje obowiązujące prawo brytyjskie, a nie waży interesów branży kreatywnej i branży AI.

Dwa rozstrzygnięcia wykładni:

1. **„Article” w sekcjach 22 i 23 oznacza przedmiot materialny** (pkt 110). Sąd Apelacyjny nie zgadza się tu z sędzią pierwszej instancji, która dopuszczała informację w postaci niematerialnej. Pobrane wagi przesłane do Wielkiej Brytanii nie są przedmiotem materialnym, więc roszczenie o wtórne naruszenie upada już z tego powodu.
2. **Nawet gdyby było inaczej, „infringing copy” musi składać się z kopii utworu albo ją zawierać** (pkt 167), w zgodzie z sędzią pierwszej instancji. Coś, co nie jest kopią, nie jest kopią naruszającą.

Apelację Getty oddalono (pkt 182). Dodatkowo Arnold uznaje, z zastrzeżeniem nierozstrzygniętego wątku programu licencyjnego, że sędzia pierwszej instancji niesłusznie przypisała Stability dystrybucję wag w Wielkiej Brytanii (pkt 181). Na wynik apelacji to nie wpływa. Sprawa amerykańska Getty przeciwko Stability pozostaje, według uzasadnienia, przed sądem w Northern District of California. Tekst wyroku czytano z kopii National Archives i z kopii PDF opublikowanej przez Courthouse News; obie podają tę samą sygnaturę i datę.

**Źródła:**

- [National Archives — [2026] EWCA Civ 1599](https://caselaw.nationalarchives.gov.uk/ewca/civ/2026/1599)
- [Courthouse News — kopia PDF wyroku](https://www.courthousenews.com/wp-content/uploads/2026/12/getty-loses-uk-ai-appeal.pdf)
- [Law360 UK — relacja z 10.12.2026](https://www.law360.com/articles/2565014/breaking-ai-models-not-a-copy-of-getty-images-ip)

### 2.2. Anglia i Walia oraz trybunały zastrzeżone: wskazówki dla osób bez pełnomocnika (14 grudnia 2026)

**14 grudnia 2026** sądownictwo publikuje „Use of AI in courts and tribunals by people without legal representation”. Wskazówki dotyczą sądów i trybunałów Anglii i Walii oraz trybunałów zastrzeżonych w Szkocji i Irlandii Północnej. Wydają je łącznie: Master of the Rolls, President of the King’s Bench Division, President of the Family Division, Senior President of Tribunals, Senior Presiding Judge i tymczasowy Deputy President of the Business and Property Division.

Tekst nie jest wiążący. Sądy mogą go uwzględnić przy zarządzaniu sprawą, w tym przy wnioskach o odrzucenie pozwu i przy kosztach. AI może pomagać i w części spraw porządkuje pismo, ale nie zastępuje porady profesjonalnej. Osoba bez pełnomocnika odpowiada za to, co wnosi.

Osiem punktów z tekstu:

1. AI jest asystentem, nie prawnikiem.
2. Pismo przedstawiające sprawę ma być możliwie krótkie; jeśli się da, do **750** słów, a dłuższe powinno zaczynać się krótkim streszczeniem.
3. Podstawy apelacji bardzo rzadko powinny przekraczać **500** słów, jeśli nie ma innej wskazówki danego sądu; szkielet argumentu nadal, jeśli się da, do 750 słów.
4. Model często odpowiada zbyt optymistycznie. Warto prosić o radę wyważoną, łącznie ze złą wiadomością.
5. Trzeba sprawdzić wszystko, co model napisał, w tym cytowane sprawy i ustawy, na przykład w Find Case Law i na legislation.gov.uk. Zmyślone fakty i argumenty bez znaczenia dla wyniku są odpowiedzialnością strony.
6. Nie wolno wklejać do AI informacji prywatnych ani poufnych otrzymanych od stron albo sądu. To ryzyko contempt of court.
7. Oświadczenie świadka ma być dowodem tej osoby, jej słowami. Nieprawdziwe albo niedokładne zeznanie może być przestępstwem krzywoprzysięstwa.
8. Sędzia może zapytać o użycie AI. Należy zapisać, jak, kiedy, którym modelem i jak sprawdzono wynik.

To osobny dokument wobec zalecenia Civil Justice Council w sprawie practice direction dla pełnomocników. Tamtego practice direction w tym oknie nie wydano.

**Źródła:**

- [Courts and Tribunals Judiciary — wskazówki z 14.12.2026](https://www.judiciary.uk/guidance-and-resources/use-of-ai-in-courts-and-tribunals-by-people-without-legal-representation/)
- [Lewis Silkin — omówienie z 15.12.2026](https://www.lewissilkin.com/insights/2026/12/15/judicial-guidance-on-the-use-of-ai-in-courts-and-tribunals-by-litigants-in-person-102oeu4)

### 2.3. Malezja: praktyka Chief Justice w sprawie pism sądowych (10 grudnia, moc od 15 grudnia 2026)

„The Star” z **16 grudnia 2026** opisuje okólnik Chief Justice Tuna Wan Ahmada Farida Wan Salleha, datowany **10 grudnia** i przejrzany przez redakcję. Weszła w życie „wczoraj”, czyli **15 grudnia**. Adwokat Foong Cheng Leong **11 grudnia** na LinkedIn podaje ten sam dzień wejścia w życie i tytuł „Practice Direction on the Use of Artificial Intelligence in Court Proceedings (Preparation of Court Documents)”. Komentarz GK Legal nazywa akt Practice Direction of the Chief Justice No. 2 of 2026. PDF-u na portalu sądownictwa w odczycie z 16 grudnia nie otwarto; publiczna lista e-Arahan Amalan nie pokazała tego tytułu w zwróconych wierszach. Poniżej są cytaty i streszczenie „The Star” oraz zbieżne streszczenie Foonga, nie numeracja akapitów z komentarza.

Akt ma dotyczyć dokumentów używanych w postępowaniach na wszystkich szczeblach w całym kraju i być czytany razem z ustawami, regulaminami i innymi wskazówkami. Dokumenty to teksty, obrazy, audio, wideo, dane i inne informacje wnoszone albo używane w sprawie, w tym pisma procesowe, affidavit, dowody załączone i stanowiska na piśmie. Użytkownicy to prawnicy, prokuratorzy, radcowie federalni, strony i świadkowie.

Zdanie cytowane przez „The Star”: z zastrzeżeniem tego aktu i polecenia sądu użycie AI przy przygotowaniu dokumentów **nie jest zakazane**. Użytkownik odpowiada za to, by treść była dokładna, istotna i nie wprowadzała w błąd. Treści błędnej nie wolno użyć. Zakazane jest użycie AI do tworzenia, projektowania, manipulowania, ulepszania, osłabiania albo fałszowania dowodu. Cytat o weryfikacji: samo sprawdzenie, że treść albo wynik AI „istnieje albo jest ważny”, **nie jest wystarczającą weryfikacją**. Trzeba też przeczytać, czy powołane sprawy, podręczniki, fragmenty i artykuły istnieją i czy oddają cytowane źródło. Przy danych wprowadzanych do narzędzia wymagane są rozsądne środki ochrony poufności, bezpieczeństwa i integralności. Użycie nie może łamać obowiązków poufności, praw własności intelektualnej ani ochrony danych. Z góry ujawniać AI nie trzeba. Sąd może nakazać ujawnienie albo wyjaśnienie. Akt nie ogranicza władzy sądu do zarządzeń w interesie wymiaru sprawiedliwości. Naruszenie może skończyć się użyciem tej władzy. Chief Justice wydał akt po konsultacji z President of the Court of Appeal oraz Chief Judges of the High Courts in Malaya, Sabah and Sarawak.

**Źródła:**

- [The Star — „CJ: AI okay for court docs”, 16.12.2026](https://www.thestar.com.my/news/nation/2026/12/16/cj-ai-okay-for-court-docs)
- [Foong Cheng Leong — streszczenie z 11.12.2026](https://www.linkedin.com/posts/foongchengleong_practice-direction-on-ai-activity-7537217086398496770-IOUP)
- [GK Legal — komentarz z 12.12.2026](https://www.gkg.legal/ai-rules-courts-authors-malaysia-practice-direction-2-2026/)

### 2.4. Włochy: nagana dyscyplinarna dla sędzi sądu apelacyjnego w Turynie (14 grudnia 2026)

Sekcja dyscyplinarna Consiglio Superiore della Magistratura **14 grudnia 2026** wymierzyła karę **censura** (nagana; druga najłagodniejsza po upomnieniu, z możliwym skutkiem dla awansu) sędzi Corte d’Appello di Torino. Depesza ANSA z Rzymu jest z **14 grudnia, 17:29**, i nie podaje imienia ani nazwiska. Il Fatto Quotidiano (15 grudnia) i Euronews (14 grudnia) podają nazwisko Annalisa Palomba. Pisemnego orzeczenia sekcji ten przegląd nie czytał. Relacje nie dają się złożyć w jeden opis skazania, więc zostają obok siebie.

ANSA: Prokurator Generalny przy Kasacji wnosił o postępowanie za naruszenie obowiązków rzetelności i staranności przez użycie ChatGPT, bez samodzielnej kontroli krytycznej, przy redakcji **27 wyroków między czerwcem a grudniem 2024**. Od tego zarzutu sekcja sędzię uniewinniła. Uznała ją winną zarzutu zwyczajowo albo poważnie nieprawidłowego zachowania wobec stron tych 27 postępowań, ich obrońców i sędziów. Opis nieistniejących powołań orzeczniczych ANSA wkłada w treść oskarżenia: strony miały mierzyć się z orzeczeniami tylko pozornie uzasadnionymi przez sędzię, opracowanymi przez program bez jej samodzielnej kontroli, z błędami i zniekształceniami, w postępowaniu karnym.

Il Fatto: skazanie obejmuje i poważne, przez ignorancję albo niewybaczalne niedbalstwo, naruszenie norm, które pisanie uzasadnienia powierzają wyłącznie sędziemu, i poważnie nieprawidłowe zachowanie wobec stron, kolegów i adwokatów. Jednocześnie sekcja uniewinniła od zarzutu wydania orzeczeń „bez uzasadnienia”, czyli od całkowitego oddania programowi wykładu faktów i prawa, oceny dowodów i powodów odrzucenia dowodów przeciwnych. Euronews jest bliższy ANSA: uniewinnienie od naruszenia obowiązków rzetelności i staranności przy redakcji oraz skazanie za poważnie nieprawidłowe zachowanie wobec uczestników, którzy dostali orzeczenia z nieistniejącymi powołaniami. Bezpośrednie żądanie strony Euronews 16 grudnia zwróciło HTTP 406; to zdanie pochodzi z tekstu zindeksowanego tego dnia, a nie z powtórnego odczytu całej strony. ANSA i Il Fatto odpowiedziały kodem 200.

Linia obrony, zgodna w Il Fatto i Euronews: sędzia używała ChatGPT i Copilota tylko do korekty języka i stylu tekstów, które sama napisała, a narzędzia podmieniły cytowania, liczby i daty tak, że tego nie zauważyła. Obrona podnosiła, że w 2024 roku CSM nie miał jeszcze zaleceń o AI. Il Fatto nazywa sprawę pierwszym takim przypadkiem, który dotarł do sekcji dyscyplinarnej, i pisze, że od decyzji można się odwołać do połączonych izb cywilnych Kasacji. Kto zawiadomił prokuraturę: według Il Fatto była pierwsza prezes Sądu Kasacyjnego Margherita Cassano, po sygnałach kolegów o osobliwościach w zaskarżonych orzeczeniach.

**Źródła:**

- [ANSA — 14.12.2026, 17:29](https://www.ansa.it/sito/notizie/cronaca/2026/12/14/sentenze-scritte-con-lia-il-csm-censura-una-giudice-di-torino_c567d37b-9cd2-4164-ad4f-c0084d0537e1.html)
- [Il Fatto Quotidiano — 15.12.2026](https://www.ilfattoquotidiano.it/2026/12/15/chatgpt-sentenze-giudice-torino-csm-notizie/8603082/)
- [Euronews — 14.12.2026](https://it.euronews.com/2026/12/14/italia-27-sentenze-scritte-con-chatgpt-il-csm-sanziona-una-giudice-della-corte-dappello-di)

### 2.5. Indie: Delhi High Court w sprawie CRL.REV.P. 716/2026 (10 grudnia 2026)

Relacja SCC Times z **15 grudnia 2026** opisuje postanowienie jednoosobowego składu, sędziego Girisha Kathpalii, wydane **10 grudnia 2026**. Samo postanowienie z serwisu sądu nie było w tym przeglądzie otwarte. Skarżący zaskarżył postanowienie sądu sesyjnego z **17 listopada 2026**, które oddaliło wniosek z art. 250 Bharatiya Nagarik Suraksha Sanhita. Tła zarzutu karnego tu nie ma; istotne jest, co sąd wyższy zrobił z placeholderem.

W pkt 8 zaskarżonego postanowienia został niewypełniony nawias: „[Insert any further submissions of the Ld. Addl. PP / Ld. Counsel for the complainant.]” Pełnomocnik skarżącego wnosił, że to ślad generowania przez AI bez namysłu sędziowskiego. Prokurator nie bronił postanowienia w tej wadzie. Sąd nazwał ujawnienie „most shocking” i powiedział, że albo użyto sztucznej inteligencji, albo stenograf wyszedł poza dopuszczalną rolę: „Either some software has dictated the impugned order or it is the stenographer, who wrote the order.” To alternatywa, nie ustalenie, że modelem był konkretny system.

Sąd polecił przesłać odpis przez Principal District and Sessions Judge, South-East, Delhi, i wezwał sędziego sesyjnego do uwag w zamkniętej kopercie w ciągu tygodnia. Dalsze postępowanie przed sądem pierwszej instancji wstrzymano do odwołania. Ponowne wyznaczenie: **20 stycznia 2027**.

**Źródła:**

- [SCC Times — relacja z 15.12.2026](https://www.scconline.com/blog/post/2026/12/15/delhi-high-court-placeholder-in-court-order-sessions-court/)

### 2.6. Kalifornia: rozporządzenie wykonawcze N-16-26 (11 grudnia 2026)

**11 grudnia 2026** gubernator Gavin Newsom wydał [rozporządzenie N-16-26](https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf). Podpisany PDF 16 grudnia zwrócił HTTP 200. Sam komunikat biura gubernatora przy żądaniu HEAD zwrócił 403; jego treść odczytano inną drogą. To nie ustawa i nie nakaz wyłączenia modeli. Gubernator każe agencjom przygotować się na projekty, które legislatura wniosła w tym tygodniu, zgodne z raportem zamówionym wcześniej: niezależna weryfikacja, protokoły wyłączenia w nagłym wypadku i limit rozwoju oraz użycia recursive self-improvement.

Z tekstu podpisanego, odczytanego 16 grudnia: Government Operations Agency, Office of Emergency Services i Business and Consumer Services Agency mają priorytetowo dawać pomoc techniczną pod szybkie wdrożenie, przeglądać badania i praktykę oraz nazywać przeszkody. GovOps ma przygotować projekt listy metryk zautomatyzowanych badań i rozwoju AI, do ewentualnego obowiązku ujawniania, tak aby dało się później debatować o limicie RSI. Cal OES ma przygotować wytyczne skutecznych protokołów powstrzymania ryzyka u dużych twórców modeli frontierowych, przy pomocy Departamentu Sprawiedliwości, pod uporządkowane wyłączenie w nagłym wypadku. Komunikat biura gubernatora wymienia osobno silniejsze stanowe standardy szyfrowania i kryptografię postkwantową w motywach. Tego przeglądu nie należy czytać jako stwierdzenia, że limit RSI albo wyłącznik już obowiązują.

**Źródła:**

- [Biuro gubernatora Kalifornii — komunikat, 11.12.2026](https://www.gov.ca.gov/2026/12/11/governor-newsom-issues-executive-order-advancing-an-emergency-shutoff-caps-on-rsi-and-stronger-encryption-to-inform-pending-legislation/)
- [Tekst podpisany N-16-26 (PDF)](https://www.gov.ca.gov/wp-content/uploads/2026/12/N-16-26-AI-Implementation.FINAL-SIGNED.pdf)

### 2.7. Unia Europejska i Polska: konsultacje dodatku do wytycznych o praktykach zakazanych

Zakazy z art. 5 ust. 1 lit. ba i bb AI Act, wprowadzone AI Omnibus, obowiązują od **2 grudnia 2026**. Dotyczą systemów, które generują albo przerabiają intymne materiały osoby identyfikowalnej bez jej zgody, oraz materiałów z dyrektywy 2011/93/UE. Samo wejście zakazów w życie przypada na poprzednie okno i nie było w przeglądzie z 9 grudnia. W tym oknie nowe jest polskie przypomnienie, nie nowy przepis.

**15 grudnia 2026** zespół ICTeam na gov.pl pisze, że Komisja Europejska zbiera uwagi do projektu wytycznych o tych dwóch zakazach, do **8 stycznia 2027, godz. 22:00**. Strona Komisji datuje otwarcie konsultacji na **2 grudnia 2026** i zamknięcie na 8 stycznia 2027, 22:00 czasu środkowoeuropejskiego. Projekt jest dodatkiem do wytycznych o praktykach zakazanych. Ma wyjaśniać pojęcia, odpowiedzialność dostawców i podmiotów stosujących, zakres oraz znaczenie zabezpieczeń. Wytyczne nie są wiążące; wykładnię autorytatywną zostawiają Trybunałowi Sprawiedliwości. Projektu PDF tego dodatku ten przegląd nie streszcza zdanie po zdaniu.

**Źródła:**

- [Komisja Europejska — konsultacje, publikacja 2.12.2026](https://digital-strategy.ec.europa.eu/en/consultations/consultation-draft-guidelines-prohibited-practices-ai-systems-generating-non-consensual-intimate)
- [Komisja Europejska — komunikat o początku stosowania zakazu, 2.12.2026](https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply)
- [gov.pl / ICTeam — komunikat z 15.12.2026](https://www.gov.pl/web/icteam/ai-act-w-praktyce--konsultacje-nowych-wytycznych-komisji-europejskiej)

---

## Czego w tym pliku świadomie nie ma

Wyrok Sądu Okręgowego w Warszawie z **13 listopada 2026**, sygn. XXII GW 724/25, o głosie lektora w reklamie, jest spoza okna. Grudniowe omówienia kancelarii nie czynią z niego wydarzenia tego tygodnia. Nie ma też, bo nie potwierdzono ich na stronie pierwotnej sądu albo rządu: zapowiedzi polityki AI kenijskiego Judicial Service Commission z agregatorów z 15 grudnia, sporu o chatbota wizowego w Nowej Zelandii opisanego tylko w jednym serwisie oraz deklaracji G20 „Doral”, której tekstu tego dnia nie czytano. Wytyczne CEPEJ z 3–8 grudnia zostają w przeglądzie z 9 grudnia.
