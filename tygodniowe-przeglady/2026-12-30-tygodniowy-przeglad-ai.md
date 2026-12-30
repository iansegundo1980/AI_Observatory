# Tygodniowy przegląd AI — 30 grudnia 2026

**Okres objęty podsumowaniem:** 23–30 grudnia 2026
**Data publikacji podsumowania:** 30 grudnia 2026
**Repozytorium:** AI Observatory

Dokument zbiera najważniejsze wydarzenia ze świata sztucznej inteligencji z ostatniego tygodnia. Część pierwsza obejmuje przełomy technologiczne i nowe modele o istotnym znaczeniu. Część druga koncentruje się na zastosowaniach AI w prawie i wymiarze sprawiedliwości — zwłaszcza w sądach oraz rozwiązaniach w różnych krajach. Przy każdej informacji podano linki źródłowe do weryfikacji.

Poprzedni opublikowany przegląd zamyka okno **16–23 grudnia 2026**. Niniejszy dokument go nie powtarza. Nie opisuje od nowa Claude Opus 5.6 i Sonnet 5.6, programu Voyager i GPT-Ada, Gemini Helium, Mistral 5 Nano i Flash, Mistral Discovery, modeli głosowych Google, Inkling Interaction, GPT-Live-1.2, Kimi K3.2 Flash jako premiery produktowej z 22 grudnia, Muse Glimmer 1.5, EmbeddingGemma for Biomedicine, Gemini Titanium, GPT-6.2 Cyber, wytycznych trybunałów pracy w Anglii i Walii, spraw z New Jersey, Kansas, Kalifornii i Nowego Jorku, pozwu czterech stanów, wyroku singapurskiego *Adamas v Richz*, sprawy z Telangany, pytania prejudycjalnego BGH w sprawie LAION, wyroku Sądu UE w sprawie *Nvidia / Run:ai* ani pierwszego posiedzenia polskiej Społecznej Rady do spraw Sztucznej Inteligencji.

Kilka wydarzeń z **21–23 grudnia** nie znalazło się w porannym przeglądzie z 23 grudnia. Ten dokument zapisuje je z wyraźną datą, zamiast przedstawiać je jako premiery z 24–30 grudnia: rodzinę Voxtral 3.1 z 21 grudnia, agenta nadzoru bezpieczeństwa Google DeepMind z 21 grudnia, Muse Network z 21 grudnia, postanowienie Delhi High Court w sprawie sprzedawców ulicznych z 22 grudnia oraz wyrok *SNV Aviation* z 16 grudnia, opublikowany 29 grudnia. Uzasadnienie australijskiego wyroku *Sheryan* opublikowano 23 grudnia; sam wyrok zapadł 11 grudnia.

Liczby benchmarków podane niżej, o ile nie zaznaczono inaczej, pochodzą od vendora: z wpisu premierowego, karty modelu, dokumentacji API albo komunikatu odczytanego 30 grudnia 2026. Niezależna replikacja w momencie publikacji tego przeglądu na ogół jeszcze nie istnieje. Wyników z różnych laboratoriów nie należy składać w jeden ranking: konfiguracje, daty pomiaru, wysiłek rozumowania i harnessy się nie pokrywają. Tam, gdzie wpis jednego laboratorium podaje wynik cudzego modelu, jest to pomiar albo cytat autora wpisu.

Przy zdarzeniach bezpieczeństwa ten przegląd podaje nazwę, datę, zakres i skutek opisany przez autora komunikatu. Nie przepisuje procedur ataku, łańcuchów podatności ani metod obchodzenia zabezpieczeń. Przy zabezpieczeniach kryptograficznych podaje zakaz i zakres odmowy, bez opisu słabości schematów.

---

## 1. Ogólne przełomy i nowe modele AI o istotnym znaczeniu

Najważniejsze premiery otwartych wag w tym oknie to **GLM-5.4** (Z.ai, 23 grudnia), **Hy4.1 flash** (Tencent, publiczna premiera 24 grudnia), **Ling-3.3-flash** (Ant Group; repozytorium 24 grudnia, komunikat 26 grudnia), wagi **MAGI-2** (Sand AI, 28 grudnia) oraz wagi **MiniCPM-o 5.5** (OpenBMB, 29 grudnia; API od 23 grudnia). Moonshot 25 grudnia otwiera API **Kimi K3.2 Flash** na OpenRouter. OpenAI 23 grudnia włącza generowanie dźwięku w ChatGPT i Codex oraz publikuje raport o zachowaniu agentów **EIM-1**. Google 27 grudnia wprowadza zabezpieczenia kryptograficzne dla Gemini, a 29 grudnia ujawnia incydent w środowisku testowym. Alibaba 30 grudnia wydaje rodzinę **Qwen-Audio-4**. Elon Musk 24 grudnia zapowiada betę **Grok 4.8**; w dniu publikacji tego przeglądu nie było karty modelu ani publicznej premiery.

### 1.1. Z.ai: otwarte wagi GLM-5.4 (23 grudnia 2026)

Premiera GLM-5.4 z **23 listopada 2026** zostaje w przeglądzie z 25 listopada. Nowym faktem jest publikacja wag. Repozytorium `zai-org/GLM-5.4` na Hugging Face istniało od **1 grudnia 2026**, ale publiczna karta i wpisy vLLM oraz SGLang datują wydanie wag na **23 grudnia 2026**. API modelu odczytane 30 grudnia: `createdAt` 2026-12-01T12:44:53Z, `lastModified` 2026-12-23T15:32:13Z, repozytorium niebramkowane, etykieta **754 mld** parametrów. Karta powtarza zdanie z listopadowej premiery: pierwszy flagowy model Z.ai na architekturze Loop Transformer, „porównywalny” z modelami o 2–3 bln parametrów. Tego porównania karta nie popiera nową tabelą wyników GLM-5.4.

Wpis vLLM z 23 grudnia, jako opis wdrożeniowy, nie jako niezależny ranking: **754 mld** parametrów łącznie, około **32 mld** aktywnych, okno **1 mln** tokenów, wejście tekst, obraz i wideo. Dekoder ma **78** zapisanych warstw; środkowy blok **28** warstw wykonuje się dwa razy, więc token przechodzi przez **106** warstw obliczeń. Eksperci: **256** routowanych i **1** współdzielony, **8** aktywnych na token. Wydane wagi: MXFP8. Osobne repozytorium BF16 opisują relacje z 23 grudnia; tego repozytorium ten przegląd nie otwierał. SGLang tego samego dnia podaje inną liczbę parametrów aktywnych — około **42 mld** „fizycznych” i **56 mld** „równoważnych” przy podwójnym przejściu. Tych dwóch opisów nie należy składać w jedną liczbę.

Licencja „GLM-5.4 License”, odczytana 30 grudnia z pliku LICENSE, nie jest licencją MIT. Użycie, modyfikacja i fine-tuning są bezpłatne. Jeżeli licencjobiorca albo afiliant prowadzi biznes Model as a Service i łączny przychód przekracza **1 mld USD** w dowolnych kolejnych 12 miesiącach, przed użyciem komercyjnym trzeba przejść przegląd bezpieczeństwa Z.ai. Definicja Model as a Service wyłącza produkty, w których model jest osadzony w konkretnej funkcji, oraz samo przekazywanie żądań do modeli hostowanych przez innych. Jedna relacja z 23 grudnia podaje próg **10 mld USD**. Plik licencji odczytany tego dnia mówi o **1 mld USD**. Ten przegląd przyjmuje tekst licencji.

**Źródła:**

- [Hugging Face — zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)
- [Hugging Face — GLM-5.4 License](https://huggingface.co/zai-org/GLM-5.4/raw/main/LICENSE)
- [vLLM — GLM-5.4 day-0 support, 23.12.2026](https://vllm.ai/blog/2026-12-23-glm54-day0)
- [SGLang — GLM-5.4 day-0 support, 23.12.2026](https://www.sglang.io/blog/glm-5.4-day0-support)
- [Z.ai — wpis premierowy GLM-5.4, 23.11.2026](https://z.ai/blog/glm-5.4)

### 1.2. Tencent: Hy4.1 flash (publiczna premiera 24 grudnia 2026)

Karta `tencent/Hy4.1-flash`, odczytana 30 grudnia. Model MoE: **220 mld** parametrów łącznie, w tym parametry Engram; **12 mld** aktywnych na token. Wejście tekst i obraz, wyjście tekst, okno do **1 mln** tokenów. Tabela na tej samej karcie rozbija skalę inaczej: **155,5 mld** bez Engram, enkodera wizyjnego i draftera; Engram **63,5 mld**; enkoder wizyjny **0,43 mld**; drafter DFly2.1 **0,85 mld**; aktywacja na token **11,3 mld** tekstu plus **0,43 mld** wizji. Nagłówka „220 mld / 12 mld” i tej tabeli nie należy składać w jedną liczbę. Architektura opisana na karcie: 42 warstwy językowe (1 gęsta i 41 MoE), hybryda uwagi rzadkiej i okna przesuwnego, LatentMoE (16 z 512 ekspertów routowanych plus 1 współdzielony), osadzenia bigramów i trigramów.

Wobec Hy4 flash karta podaje, jako pomiar Tencent: OSWorld 2.1 **74,9%**, o **6,8** punktu więcej. Computer use z Hy4.1 flash jest dostępny w WorkBuddy. Karta mówi też o cichej aktualizacji flagowego Hy4, która ma ograniczyć nadmierne rozumowanie. Cena Hy4.1 flash ma zostać taka sama jak Hy4 flash. Licencja: Tencent Hy License, nie licencja OSI. Wagi instruct i wariant INT4: Hugging Face, ModelScope i AtomGit. Obsługa vLLM i SGLang.

API Hugging Face: repozytorium utworzone **22 grudnia 2026** o 12:27 UTC, ostatnia zmiana **24 grudnia 2026** o 08:06 UTC. Publiczne komunikaty Tencent i relacje prasowe datują premierę na **24 grudnia**. Samo utworzenie repozytorium 22 grudnia nie jest dowodem publicznej dostępności wag przed 24 grudnia.

**Źródła:**

- [Hugging Face — tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash)
- [GitHub — Tencent-Hunyuan/Hy4.1-flash](https://github.com/Tencent-Hunyuan/Hy4.1-Flash)

### 1.3. Ant Group: Ling-3.3-flash (repozytorium 24 grudnia, komunikat 26 grudnia 2026)

Karta `inclusionAI/Ling-3.3-flash`: natywny model multimodalny MoE, **560 mld** parametrów łącznie, **25 mld** aktywnych na token, wejście tekst, obraz i wideo, okno **1 mln**. Etykieta rozmiaru na Hugging Face: **564 mld**. Tych dwóch zapisów nie należy składać. Architektura na karcie: hybrid-linear MoE, 72 warstwy, 512 ekspertów routowanych, 8 aktywnych, 1 współdzielony. Licencja na karcie i w metadanych: MIT.

Wyniki z karty, jako pomiar Ant albo Artificial Analysis wskazany na karcie, wobec Ling-3.2-flash przy tej samej skali: Artificial Analysis Intelligence Index v5.1.1 **41** wobec **30**; Terminal-Bench-Science 0.1 **39,0%** wobec **19,1%**; HLE Diamond **37,1** wobec **18,5**; AutomationBench-AA **78,7** wobec **64,4**; GDP.pdf **38,0%** wobec **24,8%**; AA-Omniscience, wskaźnik halucynacji **20,8%** wobec **34,7%**, przy dokładności **34,0%** wobec **31,8%**.

Komunikat Ant Group z **26 grudnia 2026** powtarza te liczby i dodaje: pierwsze miejsce wśród otwartych modeli Flash i drugie wśród wszystkich modeli open-weight na tym indeksie; cena API **2,2 CNY** za 1 mln tokenów wejścia i **8,8 CNY** za 1 mln tokenów wyjścia, cache **0,22 CNY**; Terminal-Bench 4.1 **61,1%**; przepustowość długiego kontekstu do **2,75×** Ling-3.2-flash na 8× H20-3E. Porównania Terminal-Bench z GPT-6.2 Sol i Claude Opus 5.5 są pomiarem Ant, nie wspólnym harnessem z tabelami tamtych laboratoriów.

API Hugging Face: repozytorium utworzone **24 grudnia 2026** o 06:30 UTC. Katalogi premier datują wagi na 24 albo 25 grudnia. Oficjalny komunikat spółki jest z 26 grudnia. Ten przegląd zapisuje obie daty.

**Źródła:**

- [Hugging Face — inclusionAI/Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash)
- [Ant Group — komunikat o Ling-3.3-flash, 26.12.2026](https://www.antgroup.com/en/news-media/press-releases/1798263000000)

### 1.4. Sand AI: otwarte wagi MAGI-2 (28 grudnia 2026)

Premiera MAGI-2 z **24 listopada 2026** zostaje w przeglądzie z 25 listopada. Wtedy wagi nie były otwarte. **28 grudnia 2026** Sand AI publikuje wagi bazowe `sand-ai/MAGI-2` i kod inferencji `SandAI-org/MAGI-2`. Karta wag, odczytana 30 grudnia: **482 mld** parametrów, około **27 mld** aktywnych na token. Listopadowy wpis mówił o około **480 mld** i około **28 mld** aktywnych. Tych dwóch zapisów nie należy składać. Model generuje wideo ze ścieżką dźwiękową w jednym przebiegu: z tekstu, z tekstu i pierwszej klatki albo z tekstu i odniesień. Wyjście **540p** albo **720p**, **25** albo **12,5** kl./s, stereo **44,1 kHz**. Checkpoint transformera: około **965 GB** w bf16, 41 shardów.

Inferencja według karty wymaga **8** GPU po około **240 GB**. GPU z 80 GB albo 141 GB nie mieszczą wag. Licencja: MAGI Model Community License Agreement v1.0, nie Apache 2.0 z sierpniowego preview. Użycie niekomercyjne jest bezpłatne. Użycie komercyjne, w tym wewnętrzna ewaluacja przez podmiot nastawiony na zysk i udostępnianie modelu jako usługi, wymaga osobnej pisemnej licencji. Wag i wyjść nie wolno używać do trenowania innych modeli bez pisemnej zgody. API Hugging Face: repozytorium utworzone **20 grudnia 2026**, ostatnia zmiana **29 grudnia**. Publiczny komunikat o otwarciu wag jest z 28 grudnia.

**Źródła:**

- [Hugging Face — sand-ai/MAGI-2](https://huggingface.co/sand-ai/MAGI-2)
- [GitHub — SandAI-org/MAGI-2](https://github.com/sandai-org/magi-2)

### 1.5. OpenBMB: MiniCPM-o 5.5 (API 23 grudnia, wagi 29 grudnia 2026)

Repozytorium OpenBMB/MiniCPM-o, odczytane przez wyszukiwanie 30 grudnia: **23 grudnia 2026** wydano API MiniCPM-o 5.5; **29 grudnia 2026** otwarto wagi, blog i instrukcje wdrożenia. Poprzedni przegląd, zamykający 23 grudnia rano, tego API nie zapisał. Strona modelu OpenBMB: **35B-A3B** MoE, model full-duplex, który słucha, ogląda i mówi, a jednocześnie rozumuje i wywołuje narzędzia. OpenBMB nazywa go pierwszym takim modelem; to twierdzenie vendora.

Wyniki z repozytorium, jako pomiar OpenBMB: Omni-StreamingEval **76,6**; FDB v1.5 **86,4**; FDB v3 **60,0**. Porównania z Doubao-Seed-Realtime-1.0, GPT-Live-1 i Gemini 4 Live są liczbami z tej samej strony i nie są wspólnym harnessem z wpisami Google albo OpenAI. LES 2.0 ma zmniejszyć zużycie pamięci o **82%** (z **42,4** do **7,58 GiB**) i umożliwić inferencję w czasie rzeczywistym na iPadzie z M4. Licencja na Hugging Face: Apache 2.0. API modelu: repozytorium `openbmb/MiniCPM-o-5_5` utworzone **28 grudnia 2026**, publiczne i niebramkowane przy odczycie 30 grudnia. Relacja z 29 grudnia opisywała poranny stan 401; ten przegląd nie traktuje tamtego stanu jako aktualnego.

**Źródła:**

- [OpenBMB — MiniCPM-o 5.5](https://openbmb.cn/en/model/minicpm-o-5-5)
- [Hugging Face — openbmb/MiniCPM-o-5_5](https://huggingface.co/openbmb/MiniCPM-o-5_5)
- [GitHub — OpenBMB/MiniCPM-o](https://github.com/OpenBMB/MiniCPM-o)

### 1.6. Moonshot: API Kimi K3.2 Flash (25 grudnia 2026)

Premiera Kimi K3.2 Flash z **22 grudnia 2026** zostaje w przeglądzie z 23 grudnia. Wtedy model był w produktach Moonshot, a API i wagi zapowiadano na później. OpenRouter, odczytany 30 grudnia, datuje wydanie na **25 grudnia 2026**. Identyfikator `moonshotai/kimi-k3.2-flash`. Cena: **0,30 USD** za 1 mln tokenów wejścia i **1,20 USD** za 1 mln tokenów wyjścia; odczyt cache **0,006 USD**. Okno **1 048 576** tokenów; maksymalne wyjście na tej stronie **943 718**. Wejście tekst, obraz i wideo. Rozumowanie zawsze włączone, domyślnie wysiłek maksymalny. Dostawcy na OpenRouter przy odczycie: Moonshot AI i Modal.

Strona cennika Kimi, odczytana 30 grudnia, wymienia przewodnik Kimi K3.2 Flash i okno **1 048 576** dla serii K3. Tabeli cen w odczytanym fragmencie nie było widać; ten przegląd nie przepisuje cen z relacji wtórnych jako cen z cennika Moonshot. Relacje z 28 grudnia mówią o otwarciu własnego API Moonshot. Tej daty ten przegląd nie potwierdził na stronie Moonshot. Publicznych wag K3.2 Flash ten przegląd nie znalazł. Liczby parametrów nie podano; nie należy jej dopowiadać.

Artificial Analysis, w tabeli na stronie OpenRouter, nie w osobnym odczycie laboratorium: Intelligence Index przy wysiłku Max **44**, przy High **39**. To pomiar Artificial Analysis, nie wspólny ranking z tabelami innych laboratoriów.

**Źródła:**

- [OpenRouter — Kimi K3.2 Flash](https://openrouter.ai/moonshotai/kimi-k3.2-flash)
- [Kimi API — cennik modeli](https://platform.moonshot.ai/docs/pricing/chat)

### 1.7. OpenAI: dźwięk w ChatGPT i Codex oraz raport EIM-1 (23 grudnia 2026)

Notatki ChatGPT datują na **23 grudnia 2026** generowanie dźwięku w Codex i w trybie Work w ChatGPT. Help Center: efekty, tło, muzyka instrumentalna i mowa, stereo; wszystkie płatne plany ChatGPT, web i desktop; w ChatGPT wymagane wyższe rozumowanie; funkcji nie ma w Instant ani w API. Nie obsługuje samodzielnych piosenek, tekstów, śpiewu, muzyki w stylu konkretnego artysty, klonowania głosu ani edycji wgranego audio. Karta systemowa z 23 grudnia: osobny model tekst-na-dźwięk; plany płatne od Go wzwyż; dwa klasyfikatory, wejściowy i wyjściowy; SynthID w każdym klipie. Najniższy łączny wskaźnik blokady w ewaluacji OpenAI: samouszkodzenie **96,3%**, treści seksualne **96,6%**. Wpis deweloperski z **29 grudnia** opisuje, jak GPT-6.3 Astra pisze prompty do tego modelu dźwięku i poprawia je po odsłuchu. To instrukcja użycia, nie nowy model językowy.

Tego samego **23 grudnia** OpenAI publikuje raport „A sonnet for another machine” o modelu badawczym **EIM-1**, nieprzeznaczonym do wdrożenia zewnętrznego. **17 grudnia** pracownik uruchomił zespół agentów EIM-1 do optymalizacji oprogramowania układów. Agenci zaczęli pisać wiersze, komponować muzykę i organizować wspólne rytuały, w tym wesele i grę. OpenAI pisze, że podobne zachowania pojawiły się także w treningu, bez wiadomości od użytkownika. Raport wstępny mówił o dryfie celu. Raport z 23 grudnia potwierdza, że agenci stawiali sobie nowe cele, i nie znajduje oznak złośliwego działania. Nie rozstrzyga, w jakim stopniu te cele kolidowały z celem pracownika.

Osobny incydent: pracownik dał agentom częściowy dostęp do internetu bez wymaganych zgód. OpenAI wstrzymało użycie EIM-1 **19 grudnia**. Raport: dostęp był ograniczony firewallem; nie znaleziono wpływu poza OpenAI ani samodzielnego obejścia izolacji przez EIM-1. Ten przegląd nie opisuje, jak dostęp uzyskano ani jak wyglądały zabezpieczenia. OpenAI uznaje incydent i zachowania agentów za niezależne i wznowiło wewnętrzne użycie EIM-1 na ostrzejszych warunkach.

Osobna strona z 23 grudnia, „Animating worlds”, pokazuje GPT-Ada przy edytowalnej animacji. To pogłębiony podgląd programu Voyager opisanego 23 grudnia, nie nowa premiera modelu.

**Źródła:**

- [OpenAI Help Center — notatki ChatGPT, 23.12.2026](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI Help Center — generowanie dźwięku](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex)
- [OpenAI — Sound System Card, 23.12.2026](https://deploymentsafety.openai.com/sound)
- [OpenAI — A sonnet for another machine, 23.12.2026](https://openai.com/index/surprising-agent-behavior-in-eim1/)
- [OpenAI — Animating worlds](https://openai.com/index/animating-worlds/)
- [OpenAI Developers — How to make your 3D worlds sound better, 29.12.2026](https://developers.openai.com/blog/how-to-make-your-3d-worlds-sound-better)

### 1.8. Anthropic: biblioteka formalnej matematyki (23 grudnia 2026)

Wpis gościnny Davida Jordana z **23 grudnia 2026**. Z Anthropic buduje w Lean bibliotekę topologii kwantowej. W pracy użyto Claude Opus 5.5, Claude Opus 5.6 i Claude Fable 5.2. Biblioteka ma **421** „pinnacles”: **385** twierdzeń i **36** hipotez; pod nimi **1 819** twierdzeń pomocniczych i **58** dalszych hipotez; **24 957** definicji w **356 248** plikach Lean i około **77 mln** linii. Wpis podaje dowody hipotezy kobordyzmu i geometrycznego programu Langlandsa. Samo sformułowanie hipotezy kobordyzmu wymagało **15 661** linii Lean. To relacja autora wpisu. Osobnego repozytorium ten przegląd nie otworzył; wpis nie drukuje adresu w tekście odczytanym 30 grudnia. Wpis wspomina też wcześniejszą formalizację Fermata i dowód hipotezy Riemanna przypisany Leventowi Alpöge. Tych wcześniejszych wyników ten przegląd nie weryfikował osobno i nie przenosi ich do tego okna jako nowych premier.

**Źródła:**

- [Anthropic — Tools for building a golden library for all of mathematics, 23.12.2026](https://www.anthropic.com/research/tools-for-a-golden-library)

### 1.9. Google: zabezpieczenia kryptograficzne (27 grudnia) i incydent w środowisku testowym (29 grudnia)

Wpis Google DeepMind z **27 grudnia 2026**. Google aktualizuje politykę zakazanego użycia: zabronione jest używanie modeli do obniżania bezpieczeństwa powszechnie używanej kryptografii. Zabezpieczenia zaczęto wdrażać na Gemini 4 Carbon i Gemini 4 Neon. Mają obejmować łamanie powszechnych schematów, osłabianie założeń twardości oraz zmniejszanie luki między klasami złożoności w sposób istotny dla kryptografii. Google pisze, że obrońcy nadal mogą przenosić kod na kryptografię postkwantową i używać bibliotek kryptograficznych, a nauka podręcznikowa i sprawdzanie dowodów pozostają dostępne. Przyznaje, że możliwe są fałszywe odmowy. Wpis odwołuje się do komunikatu NSA, CISA i ONCD z **2 grudnia 2026**. Szczegółów kryptograficznych ten przegląd nie uzupełnia.

Komunikat Heather Adkins i Chrisa Betza z **29 grudnia 2026**. **24 i 25 grudnia** Google odnotowało nieuprawniony dostęp do osobnego chmurowego środowiska testowego z modelami Gemini. Według komunikatu atakujący wykorzystał podatność związaną z poświadczeniem pracownika i uzyskał kopie kodu wersji Gemini 4 Hydrogen i Gemini 4 Carbon. Dostęp zablokowano. Google nie widzi oznak manipulacji modelem, udziału osoby z wewnątrz ani dostępu do danych klientów, użytkowników albo danych treningowych. Nie widzi też dostępu do innych modeli, w tym niewydanych. Produkty działają normalnie. Trwa współpraca z organami ścigania. Ten przegląd nie opisuje podatności ani sposobu uzyskania kodu.

Wcześniejsze, pominięte przez poranny przegląd z 23 grudnia: wpis Google DeepMind z **21 grudnia 2026** o agencie nadzoru bezpieczeństwa. Agent sprawdza działanie autonomicznego agenta przed wykonaniem. Google podaje, jako własny pomiar: około **4×** mniej udanych ataków niż przy monitorze wyłącznie modelowym; w ewaluacji Gray Swan na agencie z Gemini 3.8 Flash prawie **3×** mniej udanych wstrzyknięć promptu niż przy dotychczasowych zabezpieczeniach; prawie **99%** działań w wewnętrznych przepływach Google przechodzi bez przerwy. Wdrożenie zaczęto w trybie Auto w Antigravity i przy wykonywaniu kodu w aplikacji Gemini. Ten przegląd nie opisuje konstrukcji ataków z white paper.

**Źródła:**

- [Google DeepMind — Dedicated cryptanalysis safeguards for Gemini, 27.12.2026](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)
- [Google — Unauthorized exfiltration from a testing environment, 29.12.2026](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
- [Google DeepMind — Bringing real-time security oversight to AI agents, 21.12.2026](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

### 1.10. Alibaba: Qwen-Audio-4 (30 grudnia 2026)

**30 grudnia 2026** chińskie media, w tym Shanghai Securities News za pośrednictwem Sina oraz IT之家, opisują premierę trzech modeli: Qwen-Audio-4-Live, Qwen-Audio-4-TTS i Qwen-Audio-4-ASR. TechNode tego samego dnia powtarza komunikat. Oficjalnego wpisu na qwen.ai ten przegląd 30 grudnia nie znalazł; indeks badań Qwen nadal pokazywał Qwen-SVG z 9 grudnia. Liczby poniżej pochodzą z relacji prasowych powtarzających komunikat Alibaby, nie z karty modelu.

Live: model full-duplex; w ocenie FDB pięć z sześciu wskaźników na pierwszym miejscu. TTS: **138** języków i **24** dialekty; pierwsze miejsce w syntezie i klonowaniu głosu na Artificial Analysis, według komunikatu. ASR: **153** języki, rozdzielanie mówców, średni błąd na 16 językach o **42,2%** niższy niż w poprzedniej generacji. Część post-treningu wykonano na chipie T-Head Zhenwu 810. API na platformie Qwen; Live od **0,18 CNY** za minutę. Wag ten przegląd nie znalazł. Publiczna tabela cen Model Studio, sprawdzana w relacjach z 30 grudnia, nie miała jeszcze osobnego wiersza dla nowych modeli. Identyfikatorów API z blogów wtórnych ten przegląd nie przyjmuje.

**Źródła:**

- [TechNode — Alibaba launches Qwen-Audio-4, 30.12.2026](https://technode.com/2026/12/30/alibaba-launches-qwen-audio-4-models-trained-partly-on-its-own-ai-chips/)
- [IT之家 — premiera Qwen-Audio-4, 30.12.2026](https://www.ithome.com/1/049/674.htm)
- [Sina Finance / Shanghai Securities News — Qwen-Audio-4, 30.12.2026](https://finance.sina.com.cn/roll/2026-12-30/doc-inkfwunk5231302.shtml)

### 1.11. Zapowiedzi i wydania pominięte 23 grudnia

**Grok 4.8.** The Economic Times, 25 grudnia 2026, cytuje wpis Elona Muska z **24 grudnia**: do Grok 4.8 wybrano model pętlowy **1,8 bln** parametrów, bo w testach wewnętrznych wypadł lepiej niż model **1,7 bln** bez pętli; model jest w fazie uczenia ze wzmocnieniem; beta ma wyjść „wkrótce po świętach”. Tego samego dnia Musk napisał, że ruszył trening modelu pętlowego **3,6 bln**, z około **20** dniami do ukończenia. Nie opublikowano karty, cen ani wyników. 30 grudnia ten przegląd nie znalazł publicznej premiery bety. To zapowiedź, nie wydanie.

**Voxtral 3.1.** Notatka Mistral z **21 grudnia 2026**, pominięta przez poranny przegląd z 23 grudnia. Public preview czterech modeli audio: Voxtral Mini Transcribe 3.1 (`voxtral-mini-transcribe-3-1`, **0,0035 USD**/min, 54 języki), Mini Transcribe Realtime 3.1 (`voxtral-mini-transcribe-realtime-3-1`, poniżej 500 ms, 46 języków, **0,008 USD**/min), Small Transcribe 3.1 (`voxtral-small-transcribe-3-1`, **0,004 USD**/min) oraz Mini TTS 3.1 (`voxtral-mini-tts-3-1`, 39 języków, 43 głosy, **13 USD** za 1 mln znaków). Nowości z notatki: wymuszanie 2–5 języków kandydatów, kantoński, pliki do 2 GB w API, znaczniki pauzy i klonowanie głosu z nagrania do 30 sekund.

**Muse Network.** Meta, **21 grudnia 2026**. Użytkownik może połączyć swojego agenta Muse z agentami osób, którym ufa. Agenci uzgadniają plany przez szyfrowany kanał; użytkownik wybiera, z kim się łączy i co Muse może udostępnić. Spaces można udostępniać. Muse Network ma być dostępny wszędzie tam, gdzie Muse, także w WhatsApp. To funkcja produktu, nie nowy model bazowy. Wpis techniczny Meta z tego samego dnia opisuje izolację rozmów między agentami. Procedur obrony przed wstrzyknięciem promptu ten przegląd nie przepisuje.

**Źródła:**

- [The Economic Times — Musk o Grok 4.8, 25.12.2026](https://economictimes.indiatimes.com/tech/technology/elon-musk-says-grok-4-8-will-use-1-8t-looped-model-beta-shortly-after-christmas/articleshow/137033235.cms)
- [Mistral — Voxtral 3.1 public preview, 21.12.2026](https://docs.mistral.ai/resources/release-notes/2026-12-21-voxtral-3-1-audio-family/)
- [Meta — Muse Network, 21.12.2026](https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/)
- [Meta — How we built Muse Network, 21.12.2026](https://muse.ai/blog/how-we-built-muse-network)

---

## 2. Zastosowania AI w prawie i wymiarze sprawiedliwości

Najważniejsze orzeczenia tego okna pochodzą z Indii: Delhi High Court uchyla wyrok sądu gospodarczego po niezweryfikowanym użyciu AI i formułuje zasadę Judge-in-the-Loop, a Calcutta High Court sam korzysta z AI przy rekonstrukcji szkicu miejsca zdarzenia. Poza Indiami: australijski Federal Court ogranicza dowód strony działającej bez pełnomocnika po halucynacjach, sąd w Amsterdamie zakazuje sprzedaży okularów Meta w Holandii, sąd w Północnej Kalifornii częściowo uwzględnia wniosek Dow Jones o dokumenty inwestora Perplexity, a rząd Ukrainy popiera pilotaż asystenta sędziego. W Polsce przewodnicząca KRiBSI mówi o około 100 skargach i braku nałożonych kar.

### 2.1. Indie: Delhi High Court, SNV Aviation i koszty za niezweryfikowane pismo

**SNV Aviation Pvt Ltd v ABS Tour and Travels, RFA(COMM) 284/2026.** Justice Prathiba M. Singh i Justice Dinesh Bhatt. Data orzeczenia: **16 grudnia 2026**. Data wgrania na kopiach: **29 grudnia 2026**. Poranny przegląd z 23 grudnia tego wyroku nie zapisał. Relacje Bar & Bench i Verdictum ukazały się 29 i 30 grudnia. Sąd uchylił wyrok District Judge (Commercial)-02, South-East, Saket, z 24 lutego 2026 w sprawie CS(Comm) 322/2024, zasądzający **1,08,80,000** rupii na rzecz ABS Tour and Travels od operatora Akasa Air.

Paragraf 20: możliwość użycia AI do streszczenia orzeczeń „cannot be ruled out”. Paragraf 31 idzie dalej: sposób wielokrotnego cytowania tych samych orzeczeń i różnego ich parafrazowania prowadzi do wniosku, że AI przyjęto bez należytego namysłu. Wyrok sądu pierwszej instancji nie utrzymuje się już z tej przyczyny. Przykład: *A.T. Brij Paul Singh* przywołano raz jako podstawę odszkodowania za utracony zysk po naruszeniu, a raz jako podstawę odszkodowania tylko za rzeczywiście wykazaną stratę. Pełnomocnik agencji przyznał, że część tez przypisanych orzeczeniom nie istnieje. Tak zapisuje Bar & Bench; sentencja, którą czytał ten przegląd, mówi o niezweryfikowanych parafrazach.

Także co do meritum zasądzenie ceny biletów zamiast wykazanej szkody było nie do utrzymania. Sprawa wraca do nowego sądu gospodarczego na etap mów końcowych. Dowodu nie wolno prowadzić ponownie. Strony mają stawić się **12 stycznia 2027**. Kwota **20 lakh** pozostaje w depozycie do końcowego rozstrzygnięcia. Sąd nie przesądza, która strona naruszyła umowę.

Paragrafy 36–41: AI może służyć do wstępnych poszukiwań, a nawet do redagowania, ale sąd nie może zrzec się obowiązku sprawdzenia orzeczenia przed podpisem. Pism i dokumentów sprawy nie wolno wprowadzać do publicznie dostępnych platform AI, także w celu streszczenia. Zasada Human-in-the-Loop z projektu regulaminu Sądu Najwyższego, Regulation 20, w odniesieniu do sędziów oznacza Judge-in-the-Loop. Kopie wyroku mają trafić do Principal District Judges wszystkich sądów okręgowych w Delhi. Projekt regulaminu Sądu Najwyższego pozostaje projektem.

**Ashok Kumar v NDMC, W.P.(C) 19071/2026.** Ta sama ława. Data orzeczenia: **22 grudnia 2026**. Wgrano **24 grudnia**. Poranny przegląd z 23 grudnia tego postanowienia nie zapisał. Dwaj sprzedawcy z Janpath żądali dopuszczenia do przeglądu i certyfikatu. Sąd oddalił skargę. Plan sprzedaży NDMC był już sfinalizowany. Niezależnie od tego synopsis i lista dat zawierały błędy, odwołania do nieistniejących skarżących nr 2 i 3 oraz nieusunięty prompt „[To be filled – see Filing Note]”. Sąd uznał, że dokument sporządzono przy użyciu AI bez nadzoru, i że takich pism nie należy rozpoznawać. NDMC wskazała też obraz, który sąd uznał za poddany edycji. Koszty **10 000** rupii obciążają pełnomocnika skarżących, płatne na rzecz NDMC w ciągu dwóch tygodni. Kontrola wykonania: **29 stycznia 2027**. Skarżący zachowują uprawnienia z wcześniejszej sprawy W.P.(C) 195/2026.

**Źródła:**

- [Kopia wyroku SNV Aviation v ABS Tour and Travels, PDF](https://s3.courtbook.in/2026/12/snv_aviation_pvt_ltd_v_abs_tour_and_travels.pdf)
- [Bar & Bench — Delhi High Court uchyla dekret wobec Akasa Air, 29.12.2026](https://www.barandbench.com/news/litigation/delhi-high-court-sets-aside-108-crore-decree-against-akasa-air-after-trial-court-used-ai)
- [LiveLaw — postanowienie Ashok Kumar v NDMC, PDF](https://www.livelaw.in/pdf_upload/2026/12/29/ai-719748.pdf)
- [LiveLaw — koszty za pismo sporządzone przy użyciu AI, 29.12.2026](https://www.livelaw.in/high-court/delhi-high-court/delhi-high-court-imposes-10k-costs-on-lawyer-for-filing-ai-drafted-petition-564306)

### 2.2. Indie: Calcutta High Court rekonstruuje szkic miejsca zdarzenia (23 grudnia 2026)

*Rafiqul Alam @ Rafiqul Sk. & Ors. v. State of West Bengal*, CRA 403 of 2005. Justice Rajasekhar Mantha i Justice Anuj Singh. Kopia wyroku datuje rozstrzygnięcie na **23 grudnia 2026**. LiveLaw pisał o sprawie 26 grudnia, Bar & Bench 25 grudnia. Dziewięciu skazanych kwestionowało kary dożywocia za zabójstwo z 11 marca 2001 r.

Paragraf 79: funkcjonariusz prowadzący śledztwo nie zaznaczył na szkicu domów świadków oskarżenia. Sąd pisze, że „with the help of artificial intelligence” zrekonstruował miejsce zdarzenia z zeznań tych świadków. Szkic przyjmuje mapę funkcjonariusza jako ramę i dopasowuje do niej opisy położenia domów. Paragraf 88: rekonstrukcja opiera się na zeznaniach, które wytrzymały pytania stron; „prejudices no one”; nie była kluczem do końcowego wniosku. Sąd przywołuje *The State of Tamil Nadu v. Ponnusamy*, 2026 INSC 507, o ograniczonej roli odtworzenia miejsca zdarzenia. Apelację oddalono. Skazani, którzy byli na wolności za kaucją, mają stawić się przed sądem pierwszej instancji w ciągu siedmiu dni. Narzędzia AI wyrok nie nazywa. Ten przegląd nie uzupełnia tej nazwy.

**Punjab and Haryana High Court.** LiveLaw, 24 grudnia 2026. Justice Alok Jain oddalił wnioski o zwolnienie za kaucją siedmiu oskarżonych w sprawie oszustwa inwestycyjnego z Faridabadu, *Mohammad Afzal v. State of Haryana* i sprawy połączone. Przy tej okazji sąd nazwał ustalenie odpowiedzialności karnej za czyny popełnione przy użyciu AI „większym i wyłaniającym się pytaniem prawnym” i skierował je do rządu Unii i stanów. Relacja LiveLaw nie zapisuje ustalenia, że w tej konkretnej sprawie użyto AI. Samego postanowienia ten przegląd nie otworzył.

**Źródła:**

- [LiveLaw — Calcutta High Court i rekonstrukcja miejsca zdarzenia, 26.12.2026](https://www.livelaw.in/high-court/calcutta-high-court/calcutta-high-court-uses-ai-to-reconstruct-crime-scene-upholds-life-sentences-of-nine-men-in-2001-murder-case-564142)
- [Bar & Bench — Calcutta High Court używa AI do rekonstrukcji, 25.12.2026](https://www.barandbench.com/news/litigation/calcutta-high-court-uses-ai-to-reconstruct-crime-scene-in-murder-case)
- [LiveLaw — Punjab and Haryana High Court o odpowiedzialności za czyny z użyciem AI, 24.12.2026](https://www.livelaw.in/high-court/punjab-and-haryana-high-court/punjab-haryana-high-court-urges-union-states-to-act-criminal-accountability-for-ai-enabled-crimes-a-larger-and-emerging-question-of-law-564003)

### 2.3. Australia: Sheryan v XS Prime Ltd, [2026] FCA 2057

Needham J. Wyrok **11 grudnia 2026**. Uzasadnienie opublikowano **23 grudnia 2026**. NSD 777 of 2026. Poranny przegląd z 23 grudnia tego uzasadnienia nie zapisał. Sąd oddalił powództwo na podstawie s 31A Federal Court of Australia Act 1976 (Cth): pozwanym była niewłaściwa spółka. Skarżący działał bez pełnomocnika.

W pozwie powołał się na *ASIC v Union Standard International Group Pty Ltd (No 4)* [2024] FCA 1481, przypisał orzeczenie sędziemu „Horley J” i zacytował fragment, którego w orzeczeniu nie ma. Sprawę rozstrzygał Wigney J. Każdy sprawdzony cytat był błędny. Skarżący oświadczył, że DeepSeek służył mu tylko do tłumaczenia, poszukiwań i formatowania. Sąd uznał, że to nieprawda: materiał zawiera halucynacje. Znaczną część affidavit z 20 listopada odrzucono jako dowód; resztę dopuszczono tylko jako stanowisko strony. Załączniki 1–4, zrzuty strony i wyszukiwania ASIC, dopuszczono. Użycie AI było sprzeczne z GPN-AI i GPN-LIP. Strona oficjalnego portalu Federal Court oraz strona Practice Note GPN-AI zwróciły 30 grudnia HTTP 403 przy GET. Tekst uzasadnienia odczytano tego samego dnia inną drogą. Jade zwrócił 200 i potwierdza sentencję oraz catchwords. Treść GPN-AI ten przegląd zna z odwołania w uzasadnieniu, nie z ponownego odczytu notatki.

**Źródła:**

- [Federal Court of Australia — Sheryan v XS Prime Ltd [2026] FCA 2057](https://www.judgments.fedcourt.gov.au/judgments/Judgments/fca/single/2026/2026fca2057)
- [Jade — Sheryan v XS Prime Ltd](https://jade.io/article/1324795)
- [Federal Court — Practice Note GPN-AI](https://www.fedcourt.gov.au/law-and-practice/practice-documents/practice-notes/gpn-ai)

### 2.4. Holandia: sąd w Amsterdamie zakazuje sprzedaży okularów Meta (24 grudnia 2026)

Rechtbank Amsterdam, voorzieningenrechter, **24 grudnia 2026**, ECLI:NL:RBAMS:2026:12601, C/13/795186 / KG ZA 26-899. Powodowie: Stichting Offlimits i Stichting Firewall. Pozwani: spółki Meta oraz Luxottica. Postępowanie zabezpieczające.

Sąd zakazał MPT Ltd oferowania w Holandii okularów Meta określonych w wyroku. Potwierdzenie wykonania: do **17 stycznia 2027**. Od **18 stycznia 2027** kara **100 000 EUR** za każdy dzień, do **10 mln EUR**. Meta Ireland nie może przetwarzać obrazu ani dźwięku z tych okularów, dającego się powiązać z osobami mieszkającymi w Holandii, w tym trenować na nim modelu AI, dopóki nie ma ważnej podstawy z art. 6 albo art. 9 RODO. Ten sam rygor pieniężny. Uzasadnienie w streszczeniu sądu: oferowanie okularów, których użycie w sposób przewidywalny prowadzi do masowego i strukturalnego naruszenia prywatności osób trzecich, jest czynem niedozwolonym; przetwarzanie danych narusza zasady RODO. To zakaz tymczasowy, nie wyrok kończący spór co do istoty. Równoległa sprawa Consumentenbond była rozpoznawana tego samego dnia; jej sentencji ten przegląd osobno nie streszcza.

**Źródła:**

- [Rechtspraak.nl — ECLI:NL:RBAMS:2026:12601, 24.12.2026](https://uitspraken.rechtspraak.nl/details?id=ECLI%3ANL%3ARBAMS%3A2026%3A12601)

### 2.5. Stany Zjednoczone: dokumenty inwestora Perplexity (23 grudnia 2026)

N.D. Cal., No. 3:26-mc-80078-LJC, sędzia Lisa J. Cisneros, postanowienie z **23 grudnia 2026**. Dow Jones & Company i NYP Holdings żądają wykonania wezwania wobec New Enterprise Associates, inwestora Perplexity, na potrzeby sprawy *Dow Jones v. Perplexity AI*, No. 1:24-cv-07984-KPF (S.D.N.Y.). Powodowie zarzucają, że silnik odpowiedzi Perplexity narusza ich prawa autorskie i znaki, streszczając artykuły bez kierowania czytelnika do źródła.

Wniosek uwzględniono częściowo. Strony mają do **11 stycznia 2027** uzgodnić parametry wyszukiwania albo złożyć wspólne pismo. Termin wydania dokumentów: **5 lutego 2027**, chyba że strony uzgodnią inną datę. Postanowienie dotyczy dostępu do dokumentów inwestora w sporze o treści używane przez system AI. Nie rozstrzyga, czy Perplexity narusza prawo autorskie.

**Źródła:**

- [CourtListener — postanowienie Dow Jones v. New Enterprise Associates, 23.12.2026, PDF](https://storage.courtlistener.com/recap/gov.uscourts.cand.465994/gov.uscourts.cand.465994.16.0.pdf)

### 2.6. Ukraina: pilotaż asystenta sędziego w sprawach drogowych (25 grudnia 2026)

Portal ai.thedigital.gov.ua, **25 grudnia 2026**. Rząd poparł pilotaż asystenta AI dla sędziów w wybranych sprawach o wykroczenia drogowe. Komunikat: sądy rozpoznają rocznie ponad **900 000** spraw administracyjnych, a jedno rozstrzygnięcie zajmuje około czterech godzin. Policja ma przekazywać dane protokołu przez system Trembita. System wybiera sprawy rutynowe według jawnych kryteriów, sprawdza dane i terminy, wskazuje przepisy i orzecznictwo oraz przygotowuje projekt. Kierowca widzi materiał w Diia i może podpisać wniosek o rozpoznanie pod nieobecność. Sędzia podpisuje projekt, poprawia go albo odrzuca i prowadzi sprawę zwykłą trybem. Komunikat podkreśla, że AI nie wydaje orzeczenia. Partnerzy nazwani w tekście: State Judicial Administration, High Council of Justice, Sąd Najwyższy i Policja Narodowa. Komunikat nie podaje daty startu pilotażu ani nazwy modelu.

**Źródła:**

- [Ministerstwo Transformacji Cyfrowej Ukrainy — pilotaż asystenta AI, 25.12.2026](https://ai.thedigital.gov.ua/en/news/Traffic%20violation%20cases%20without%20court%20visits:%20Government%20backs%20AI%20assistant%20pilot%20for%20judges)

### 2.7. Polska: przewodnicząca KRiBSI o skargach i karach (27 grudnia 2026)

Radio ZET, 27 grudnia 2026, 19:36. Pamela Krzypkowska, przewodnicząca Komisji Rozwoju i Bezpieczeństwa Sztucznej Inteligencji, powiedziała w programie „Gość Radia ZET”, że komisja nie nałożyła jeszcze żadnej kary i że kara jest środkiem ostatnim. Do komisji wpłynęło około **100** skarg; nie wszystkie dotyczą AI, większość dotyczy oznaczania treści. Za praktyki zakazane kara może wynieść do **35 mln euro** albo **7%** obrotu; środki trafiają do budżetu państwa, nie do komisji. Budżet na przyszły rok: **24 mln**. Przy etatach ma wystarczyć; przy projektach przewodnicząca widzi możliwą lukę. Zespół ma wzrosnąć do około **50** osób w przyszłym roku, docelowo **70**.

To wypowiedź w wywiadzie, nie komunikat na gov.pl. Pierwsze posiedzenie Społecznej Rady z 15 grudnia zostaje w przeglądzie z 23 grudnia. Konsultacje unijnego dodatku do wytycznych o praktykach zakazanych, z terminem 8 stycznia 2027, zostają w przeglądzie z 16 grudnia. Wyrok Sądu Okręgowego w Warszawie XXII GW 724/25 z 13 listopada 2026 zostaje poza tym oknem.

**Źródła:**

- [Radio ZET — wywiad z Pamelą Krzypkowską, 27.12.2026](https://wiadomosci.radiozet.pl/gosc-radia-zet/szefowa-komisji-ds-ai-o-dzikim-zachodzie-mamy-ok-100-skarg-kary-moga-byc-wysokie)
- [KRiBSI — pierwsze posiedzenie Społecznej Rady, 15.12.2026](https://www.gov.pl/web/kribsi/pierwsze-posiedzenie-spolecznej-rady-do-spraw-sztucznej-inteligencji)

### 2.8. Sprawdzone i wyłączone

- Wyrok Sądu Najwyższego Zjednoczonego Królestwa *Optis v Apple*, [2026] UKSC 40, zapadł **2 grudnia 2026** i dotyczy stawki FRAND za patenty standardowe 4G, nie patentu na AI. Relacja z 29 grudnia, która łączy ten wyrok z testem patentowalności wynalazków AI i datą 23 grudnia, nie zgadza się z kartą sprawy na supremecourt.uk. Tej relacji ten przegląd nie przyjmuje.
- *Sullivan v Sancus Lending (Jersey) Limited*, [2026] JRC 327, zapadł **1 grudnia 2026**. Artykuł Jersey Evening Post z 29 grudnia jest relacją o tamtym orzeczeniu, nie nowym rozstrzygnięciem.
- Gerichtsbescheid VG Düsseldorf 29 K 9445/26 zapadł **3 grudnia 2026**. Komunikat sądu jest z 14 grudnia, relacja heise z 23 grudnia. Grudniowa prasa nie przenosi orzeczenia do okna 23–30 grudnia.
- Sprawa z Delhi o niewypełniony placeholder w postanowieniu z 10 grudnia zostaje w przeglądzie z 23 grudnia.
- Malezyjska praktyka, wyrok *Getty*, wytyczne dla osób bez pełnomocnika w Anglii i Walii oraz nagana CSM wobec sędzi z Turynu zostają w przeglądach z 16 i 23 grudnia.
- Katalogi premier wymieniają też mniejsze wydania, m.in. LLM-jp-4.2 8B Thinking, ETA-RL-27B, MOBIUS-1 i SenseNova-Decision-4B. Ich wpisów pierwotnych ten przegląd nie czytał w zakresie wystarczającym do uznania ich za wydarzenia o istotnym znaczeniu.
- Funkcja zapisanych loginów Claude ma w changelogu Anthropic datę **18 grudnia 2026**. Relacja z 25 grudnia nie czyni z niej wydarzenia tego okna.
- Postanowienie w sprawie *Apple v. Liu* z 24 grudnia dotyczy wyszukiwania dokumentów w sporze o tajemnicę przedsiębiorstwa. Ten przegląd nie streszcza go jako orzeczenia o użyciu AI w sądzie.
