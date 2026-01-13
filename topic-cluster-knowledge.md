---
name: topic-cluster-knowledge
description: Wiedza o tworzeniu klastrów tematycznych opartych na nowoczesnym SEO (encje, query fan-out, intencja wyszukiwania, grupowanie semantyczne, SiteFocus/SiteRadius). Agent topic-cluster automatycznie wykorzystuje tę wiedzę przy układaniu klastrów.
---

# 📚 Topic Cluster Knowledge Base - Klastry Tematyczne

Ta wiedza jest automatycznie wykorzystywana przez agenta `topic-cluster` podczas tworzenia klastrów tematycznych ze słów kluczowych.

---

## 🎯 Czym jest klaster tematyczny?

**Klaster tematyczny** to grupa słów kluczowych (zapytań) zgrupowanych wokół wspólnej:
- **Encji rdzennej** (core entity) - głównego tematu
- **Intencji użytkownika** (core intent) - co użytkownik chce osiągnąć
- **Grupy docelowej** (core target) - kto szuka tych informacji

### Struktura klastra: Pillar + Clusters

```
PILLAR PAGE (strona główna klastra)
    └─ "SEO Marketing" (główny temat)
         ├─ Cluster 1: "Keyword Research" (subtemat informacyjny)
         ├─ Cluster 2: "On-Page SEO" (subtemat techniczny)
         ├─ Cluster 3: "Link Building" (subtemat strategiczny)
         └─ Cluster 4: "Local SEO" (subtemat lokalny)
```

**Nie chodzi o grupowanie synonimów**, ale o **mapowanie customer journey** od problemu do rozwiązania.

---

## 🧠 Encje w kontekście klastrów

### Czym są encje?

**Encja** to jednoznacznie rozpoznawalny byt (obiekt, pojęcie, koncept), który dla Google ma **konkretne znaczenie niezależne od słów, którymi jest opisany**.

> **Encja = „coś", co da się zidentyfikować, nazwać i odróżnić od innych „rzeczy"**

### Przykłady encji

**Encje konkretne:**
- Osoba: _Elon Musk_
- Firma: _Google_
- Marka: _Nike_
- Miejsce: _Warszawa_
- Produkt: _iPhone 15_

**Encje abstrakcyjne:**
- Pojęcie: _SEO_
- Proces: _content marketing_
- Problem: _płaskostopie_
- Kategoria: _buty do biegania_
- Rola: _konsultant SEO_

### Jak encje działają w wyszukiwarce?

Google:
1. **Rozpoznaje encje** w tekście (Named Entity Recognition)
2. **Rozstrzyga disambiguation** - która encja ("Apple" firma vs "apple" owoc)
3. **Tworzy embeddings** - matematyczne reprezentacje znaczeń
4. **Analizuje relacje** między encjami (Knowledge Graph, trójki semantyczne)

### Entity Salience - określanie głównego tematu

**Entity salience** = istotność danej encji w dokumencie

Google ocenia:
- **Umiejscowienie strukturalne**: tytuł, H1, intro, wnioski
- **Spójność kontekstową**: czy encja definiuje oś narracyjną
- **Relacje między encjami**: jak encje są powiązane

**Pytanie, na które odpowiada entity salience:**
> O czym przede wszystkim jest ta strona?

### Planowanie encji w klastrze

**Core Entity** (encja rdzeniowa):
- Główny temat klastra (pillar page)
- Przykład: "CRM dla MŚP"

**Supporting Entities** (encje wspierające):
- Encje wyjaśniające problem
- Encje reprezentujące rozwiązania
- Encje ustanawiające kryteria oceny
- Encje dostarczające kontekst

**Przykład dla "cloud data warehouses":**
```
Core Entity: cloud data warehouse
Supporting Entities:
  - Use cases (zastosowania)
  - Modele cenowe
  - Skalowalność
  - Bezpieczeństwo
  - Dostawcy (Snowflake, BigQuery, Redshift)
  - Alternatywy (data lakes)
```

### Atrybuty z Google API Content Warehouse

Z wycieku danych Google wiemy o kluczowych atrybutach:
- **EntityAnnotations** - wyodrębnione encje przypisane do dokumentów
- **topicEmbeddingsVersionedData** - wektory tematyczne dla klasteryzacji
- **site2vecEmbeddingEncoded** - embeddings na poziomie serwisu
- **siteFocusScore, siteRadius** - spójność tematyczna serwisu
- **contentEffort** - oryginalność i głębia treści

---

## 🌐 Query Fan-out - od zapytania do sieci intencji

### Czym jest Query Fan-out?

**Query Fan-out** to strategia pokrywania nie jednej frazy, ale **całej customer journey** od problemu do rozwiązania.

Nie optymalizujemy pod pojedyncze słowo kluczowe, ale pod **sieć intencji**.

### Przykładowa ścieżka Query Fan-out

```
1. "co to jest AI Overviews?" (informacyjne)
    ↓
2. "jak pozycjonować się w AI Overviews?" (praktyczne)
    ↓
3. "narzędzia do monitorowania AI Overviews" (komercyjne)
    ↓
4. "wykup plan AI Overviews tool" (transakcyjne)
```

Każdy etap = osobna intencja = potencjalnie osobna strona w klastrze.

### Core Entity + Core Intent + Core Target

**Topical authority** nie funkcjonuje encyklopedycznie, ale **funkcjonalnie**:

```
Core Entity: AI Overviews (o czym mówimy)
Core Intent: Nauczyć się pozycjonować (co chcemy osiągnąć)
Core Target: Specjaliści SEO (kto szuka)
```

### Entity-first i Information Gain

**Podejście entity-first:**
- Encja w tytule, H1, intro, wnioskach
- Spójna narracja wokół encji
- Wyraźne relacje między encjami

**Information Gain:**
> Google promuje treści, które wnoszą coś NOWEGO

Analiza konkurencji:
1. Co pokrywa top 10?
2. Jakie fakty, dane, przykłady mają?
3. Czego im brakuje? (information gap)
4. Uzupełnij luki + dodaj własną perspektywę

**Keyword gap → Information gap**

### Query Fan-out jako proces ciągły

To nie jednorazowa akcja, ale **iteracyjny proces**:
- Śledzenie zmian w AI Overviews
- Monitorowanie "People Also Ask"
- Identyfikowanie nowych luk treściowych
- Rozbudowa istniejących klastrów
- Przeciwdziałanie content decay

---

## 📏 SiteFocus Score i SiteRadius - spójność tematyczna

### SiteFocusScore

**SiteFocusScore** = wskaźnik koncentracji tematycznej

Mierzy, jak bardzo treści na stronie koncentrują się wokół danego tematu.

**Im wyższy wynik → większa spójność tematyczna**

### SiteRadius

**SiteRadius** = wskaźnik oddalenia od głównego tematu

Mierzy, na ile każda podstrona odbiega od głównego tematu witryny.

**Im niższy radius → lepsze fokusowanie**

### Jak to działa matematycznie?

Google wykorzystuje **embeddings** (wektorowe reprezentacje tekstu):
- **pageEmbeddings** - wektor reprezentujący podstronę
- **siteEmbeddings** - wektor reprezentujący całą witrynę

Oblicza **odległość cosinusową** między wektorami:
- Bliska odległość = podobne tematy
- Daleka odległość = różne tematy

### Po co Google to mierzy?

**3 kluczowe pytania:**
1. Czy strona ma nadrzędną tematykę?
2. Które treści należą do tej dziedziny?
3. Czy witryna to wyczerpujące źródło wiedzy w temacie?

**Cel:** Identyfikacja topical authority i wykrycie wielotematycznych zapleczy.

### Praktyczne zastosowanie

**Pokryj temat w całości:**

✅ **DOBRE** - sklep z żyrandolami:
- FAQ o żyrandolach
- Intencje zakupowe (porównania, ceny)
- Porady montażowe
- Style żyrandoli
- Żyrandole do konkretnych wnętrz

❌ **ZŁE** - sklep z żyrandolami:
- Ogólne porady o urządzaniu wnętrz
- Artykuły o zasłonach i dywanach (bez kontekstu żyrandoli)
- Random content lifestyle

**Zasada:** Kwestie poboczne poruszaj TYLKO w kontekście głównego tematu.

---

## 🎯 Intencja Wyszukiwania (Search Intent)

### 4 typy intencji

| Intencja | Przykład Query | Co user chce? | Content Type |
|----------|---------------|--------------|--------------|
| **Informacyjna** | "co to jest SEO" | Zrozumieć koncept | Guide, Tutorial, Definition |
| **Nawigacyjna** | "google analytics login" | Znaleźć konkretną stronę | Landing page, Login |
| **Komercyjna** | "najlepsze narzędzie SEO 2026" | Porównać przed zakupem | Comparison, Review, Listicle |
| **Transakcyjna** | "kup plan Ahrefs" | Kupić teraz | Pricing, Product page |

### Jak rozpoznać intencję?

**1. Analiza SERP:**
- Co dominuje w top 10?
- Jakie typy stron (blog, e-commerce, Wikipedia)?
- Jakie SERP features (FAQ, PAA, Shopping)?

**2. Analiza słów sygnałowych:**

```
Informacyjna: co, jak, dlaczego, kiedy, gdzie, czym jest
Nawigacyjna: [nazwa marki], login, strona, oficjalny
Komercyjna: najlepszy, porównanie, vs, alternatywy, opinie, recenzja
Transakcyjna: kup, cena, oferta, sklep, zamów, darmowa dostawa
```

**3. Analiza query modifiers:**

```
2024, 2025, 2026 = świeżość (często informacyjna/komercyjna)
dla początkujących = edukacyjna (informacyjna)
cena, ile kosztuje = pre-transakcyjna (komercyjna)
tutorial, poradnik, instrukcja = informacyjna
```

### Mixed Intent (intencja mieszana)

Niektóre zapytania mają **mixed intent**:

```
Query: "wordpress SEO"
- Informacyjna (60%): "jak zrobić SEO w WordPress"
- Komercyjna (30%): "najlepsze wtyczki SEO WordPress"
- Transakcyjna (10%): "plugin Yoast premium"
```

**W klastrze:** Pokryj wszystkie sub-intencje osobnymi stronami.

### Dopasowanie intent w klastrze

**KRYTYCZNE ZASADY:**

❌ **Intent Mismatch:**
```
Query: "co to jest SEO" (informacyjna)
→ Strona: Pricing page (transakcyjna)
= ŹLE!
```

✅ **Intent Match:**
```
Query: "co to jest SEO" (informacyjna)
→ Strona: Educational guide
Query: "kup audyt SEO" (transakcyjna)
→ Strona: Pricing / Contact
```

---

## 🔗 Grupowanie Semantyczne (Semantic Clustering)

### Czym jest grupowanie semantyczne?

**Semantic clustering** = grupowanie słów kluczowych według **znaczenia**, nie dosłownych słów.

### 3 poziomy podobieństwa

**1. Lexical (leksykalne) - TO NIE WYSTARCZY:**
```
"buty do biegania"
"buty do biegania nike"
"buty do biegania damskie"
→ Tylko warianty gramatyczne/modyfikatory
```

**2. Semantic (semantyczne) - LEPIEJ:**
```
"buty do biegania"
"obuwie sportowe do joggingu"
"adidasy do maratonu"
→ Różne słowa, to samo znaczenie
```

**3. Intent-based (oparte o intencję) - NAJLEPIEJ:**
```
Klaster "Buty do biegania":
- "jakie buty do biegania wybrać" (informacyjna)
- "buty do biegania ranking 2026" (komercyjna)
- "kup buty nike pegasus" (transakcyjna)
→ Ta sama encja, różne intencje = różne strony
```

### Techniki grupowania

#### 1. Embeddings + Cosine Similarity

```python
# Pseudo-code
keywords = ["SEO audit", "audyt SEO", "przegląd SEO", "analiza SEO"]

embeddings = model.encode(keywords)
similarity_matrix = cosine_similarity(embeddings)

# Grupuj keywords z similarity > 0.85
clusters = group_by_threshold(similarity_matrix, threshold=0.85)
```

**Narzędzia:**
- OpenAI embeddings (text-embedding-3-large)
- Sentence Transformers
- Google Universal Sentence Encoder

#### 2. SERP Overlap Analysis

```
Keyword A: "najlepsze narzędzie SEO"
Keyword B: "top narzędzia SEO 2026"

→ Sprawdź top 10 wyników dla obu
→ Jeśli overlap > 60% = ten sam klaster (jedna strona)
→ Jeśli overlap < 40% = osobne klastry (osobne strony)
```

**Narzędzia:**
- SEMrush Keyword Clustering
- Ahrefs Keyword Clustering
- Custom scripts (Python + SERP API)

#### 3. TF-IDF + LDA (Topic Modeling)

**TF-IDF** = Term Frequency-Inverse Document Frequency
- Identyfikuje ważne słowa w kontekście całego korpusu

**LDA** = Latent Dirichlet Allocation
- Odkrywa ukryte tematy w zbiorze dokumentów

```python
# Pseudo-code
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.decomposition import LatentDirichletAllocation

# Utwórz TF-IDF matrix
vectorizer = TfidfVectorizer(max_features=1000)
tfidf_matrix = vectorizer.fit_transform(keyword_list)

# LDA topic modeling
lda = LatentDirichletAllocation(n_components=10)
topics = lda.fit_transform(tfidf_matrix)

# Grupuj keywords według dominującego topicu
```

### Praktyczne zasady grupowania dla klastrów

**ZASADA 1: Jedna intencja = jeden klaster**

```
❌ ZŁE (mixed intent w jednym klastrze):
Klaster: "SEO"
  - co to jest SEO (informacyjna)
  - najlepsze narzędzia SEO (komercyjna)
  - kup audyt SEO (transakcyjna)

✅ DOBRE (osobne klastry):
Klaster 1: "SEO - Edukacja" (informacyjna)
  - co to jest SEO
  - jak działa SEO
  - podstawy SEO

Klaster 2: "SEO - Narzędzia" (komercyjna)
  - najlepsze narzędzia SEO
  - porównanie narzędzi SEO
  - alternatywy dla Ahrefs

Klaster 3: "SEO - Usługi" (transakcyjna)
  - audyt SEO cena
  - zamów audyt SEO
  - agencja SEO
```

**ZASADA 2: Query Fan-out w klastrze**

Każdy klaster to customer journey:

```
Klaster: "Email Marketing"

Pillar: "Email Marketing Guide" (informacyjna)
  ↓
Cluster 1: "Email Marketing Benefits" (informacyjna - awareness)
Cluster 2: "Email Marketing Tools Comparison" (komercyjna - consideration)
Cluster 3: "Mailchimp vs SendGrid" (komercyjna - decision)
Cluster 4: "Buy Mailchimp Plan" (transakcyjna - purchase)
```

**ZASADA 3: Encja rdzeniowa + kontekst**

```
Core Entity: "CRM"

Konteksty (osobne klastry):
- CRM dla małych firm (target: SMB)
- CRM dla e-commerce (target: online stores)
- CRM z integracją email (feature-specific)
- Darmowe CRM (price-sensitive)
```

**ZASADA 4: Long-tail zawsze w kontekście**

```
❌ ZŁE:
Osobne strony dla każdego long-tail:
- "buty do biegania nike rozmiar 42"
- "buty do biegania nike rozmiar 43"
- "buty do biegania nike rozmiar 44"

✅ DOBRE:
Jedna strona produktu z filtrem rozmiaru:
- "Buty do biegania Nike Pegasus"
  (+ selektor rozmiaru, dynamiczny URL)
```

---

## 📊 Metodologia tworzenia klastrów tematycznych

### Krok 1: Eksport danych z Senuto

**Wymagane kolumny:**
- Słowo kluczowe
- Śr. mies. liczba wyszukiwań (search volume)
- CPC
- Wariacje (warianty keywords)
- Sezonowość (opcjonalnie)

### Krok 2: Analiza encji

**Dla każdego keyword identyfikuj:**
1. **Core Entity** - główna encja (np. "CRM", "SEO", "buty do biegania")
2. **Entity Type** - typ encji (produkt, usługa, pojęcie, problem)
3. **Entity Salience** - czy to główny temat, czy kontekst?

**Grupowanie wstępne:**
- Keywords z tą samą core entity → potencjalny klaster

### Krok 3: Analiza intencji

**Dla każdego keyword określ:**
- Informacyjna / Nawigacyjna / Komercyjna / Transakcyjna
- Sub-intent (awareness / consideration / decision / purchase)

**Podział klastrów:**
- Różne intencje = osobne klastry (nawet jeśli ta sama encja)

### Krok 4: Semantic Similarity

**Dla keywords w tym samym pre-klastrze:**
1. Wygeneruj embeddings
2. Oblicz cosine similarity
3. Threshold: similarity > 0.80 = ten sam klaster

### Krok 5: SERP Analysis (opcjonalnie)

**Dla niepewnych przypadków:**
- Sprawdź top 10 dla obu keywords
- Jeśli overlap > 60% = ten sam klaster
- Jeśli overlap < 40% = osobne klastry

### Krok 6: Query Fan-out Mapping

**Dla każdego klastra ustal:**
1. **Pillar** - główna strona (najogólniejsza intencja)
2. **Clusters** - podstrony (specific intencje)
3. **Customer Journey** - kolejność kroków

**Przykład:**
```
Pillar: "CRM Software Guide" (informacyjna)
  ├─ Cluster 1: "What is CRM" (informacyjna - basics)
  ├─ Cluster 2: "CRM Benefits" (informacyjna - value)
  ├─ Cluster 3: "Best CRM Tools 2026" (komercyjna)
  ├─ Cluster 4: "CRM Pricing Comparison" (komercyjna)
  └─ Cluster 5: "CRM Free Trial" (transakcyjna)
```

### Krok 7: Priorytetyzacja klastrów

**Scoring klastrów według:**

```
Cluster Priority Score =
  (Total Search Volume × 0.4) +
  (Business Intent × 0.3) +
  (Competition × 0.2) +
  (Content Gap × 0.1)

Gdzie:
- Total Search Volume = suma volumenu wszystkich keywords w klastrze
- Business Intent = 1.0 (transakcyjna), 0.7 (komercyjna), 0.4 (informacyjna)
- Competition = (100 - avg keyword difficulty) / 100
- Content Gap = czy mamy content na ten temat? (0 = tak, 1 = nie)
```

**Output:**
- High Priority (score > 70): Twórz natychmiast
- Medium Priority (score 40-70): Plan na Q2
- Low Priority (score < 40): Backlog

---

## ⚠️ Typowe błędy przy tworzeniu klastrów

### 1. Keyword stuffing zamiast semantic clustering

❌ **ZŁE:**
```
Klaster według dosłownych fraz:
- "buty do biegania"
- "buty do biegania damskie"
- "buty do biegania męskie"
- "buty do biegania nike"
→ 4 osobne strony (content duplication!)
```

✅ **DOBRE:**
```
Jeden klaster "Buty do biegania":
- Jedna strona kategorii z filtrami (płeć, marka)
- Semantic variants obsługiwane przez tę samą stronę
```

### 2. Ignorowanie intencji

❌ **ZŁE:**
```
Klaster: "SEO"
- co to jest SEO (informacyjna)
- kup audyt SEO (transakcyjna)
→ Jedna strona dla dwóch różnych intencji
```

✅ **DOBRE:**
```
Klaster 1: "SEO Edukacja"
  - Strona edukacyjna (blog post)

Klaster 2: "SEO Usługi"
  - Strona sprzedażowa (service page)
```

### 3. Zbyt szerokie klastry

❌ **ZŁE:**
```
Klaster: "Marketing"
- SEO
- PPC
- Social Media
- Email Marketing
- Content Marketing
→ Za szeroko! (SiteRadius będzie wysoki)
```

✅ **DOBRE:**
```
Osobne klastry:
- "SEO Marketing"
- "PPC Marketing"
- "Email Marketing"
→ Każdy z własnym pillar + clusters
```

### 4. Zbyt wąskie klastry

❌ **ZŁE:**
```
Osobne klastry:
- "buty do biegania 2024"
- "buty do biegania 2025"
- "buty do biegania 2026"
→ To ten sam temat! (content decay handling)
```

✅ **DOBRE:**
```
Jeden klaster:
- "Buty do biegania" (aktualizowany co roku)
- Rok w tytule meta: "Najlepsze buty do biegania 2026"
```

### 5. Brak Query Fan-out

❌ **ZŁE:**
```
Jedna strona:
- "SEO Guide" (informacyjna)
→ Nie pokrywa customer journey!
```

✅ **DOBRE:**
```
Query fan-out:
1. "Co to jest SEO" (awareness)
2. "Jak zrobić SEO" (learning)
3. "Narzędzia SEO" (consideration)
4. "Agencja SEO" (decision)
```

### 6. Ignorowanie information gain

❌ **ZŁE:**
```
Kopiowanie struktury konkurencji 1:1
→ Brak unikalnej wartości
→ Redundantny wynik (Google filtruje)
```

✅ **DOBRE:**
```
Analiza konkurencji + dodanie:
- Unikalnych case studies
- Własnych danych/badań
- Nowych perspektyw
→ Information gain!
```

---

## 🛠️ Narzędzia do tworzenia klastrów

### 1. Keyword Clustering

**Automatyczne:**
- SEMrush Keyword Clustering (płatne)
- Ahrefs Keyword Clustering (płatne)
- Keyword Insights (płatne)

**Custom (Python):**
- OpenAI API (embeddings)
- Sentence Transformers
- scikit-learn (clustering algorithms)

### 2. SERP Analysis

- DataForSEO API
- Serpstat API
- Custom scrapers (Selenium/Playwright)

### 3. Intent Classification

**Manual:**
- Analiza SERP features
- Analiza query modifiers
- Competitor analysis

**AI-powered:**
- ChatGPT/Claude (bulk classification)
- Custom ML models (BERT fine-tuned)

### 4. Embeddings & Similarity

**OpenAI:**
```python
from openai import OpenAI
client = OpenAI()

embeddings = client.embeddings.create(
    input=["keyword1", "keyword2"],
    model="text-embedding-3-large"
)
```

**Sentence Transformers:**
```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('paraphrase-multilingual-mpnet-base-v2')
embeddings = model.encode(["keyword1", "keyword2"])
```

---

## 📈 Output klastrowania

### Idealny output zawiera:

```markdown
# KLASTER: [Nazwa Klastra]

**Core Entity:** [główna encja]
**Core Intent:** [główna intencja]
**Core Target:** [grupa docelowa]
**Priority Score:** [0-100]

## Keywords w klastrze

| Keyword | Volume | Intent | CPC | Typ |
|---------|--------|--------|-----|-----|
| [keyword 1] | 10000 | Informacyjna | 5 zł | Pillar |
| [keyword 2] | 5000 | Komercyjna | 12 zł | Cluster |
| [keyword 3] | 2000 | Transakcyjna | 25 zł | Cluster |

## Query Fan-out (Customer Journey)

1. **Awareness** (informacyjna)
   - [keyword]
   → Content: Blog post / Guide

2. **Consideration** (komercyjna)
   - [keyword]
   → Content: Comparison / Review

3. **Decision** (transakcyjna)
   - [keyword]
   → Content: Product page / Pricing

## Content Plan

### Pillar Page
- **URL:** /pillar-slug
- **Title:** [SEO title]
- **Word Count Target:** 3000-5000
- **Core Entity:** [encja]
- **Supporting Entities:** [lista]

### Cluster Pages
- **Cluster 1:** [tytuł]
  - URL: /cluster-1-slug
  - Word Count: 2000-3000
  - Internal links: pillar + related clusters

## Information Gain Opportunities

- [ ] Gap 1: [czego brakuje konkurencji]
- [ ] Gap 2: [unikalna perspektywa]
- [ ] Gap 3: [własne dane/case studies]

## Internal Linking Strategy

```
Pillar → link to ALL clusters
Cluster 1 ↔ Cluster 2 (related topics)
Cluster 2 ↔ Cluster 3 (customer journey)
```
```

---

## 🎓 Best Practices - Podsumowanie

### ✅ DO:

1. **Grupuj według intencji, nie leksykalnie**
2. **Mapuj query fan-out (customer journey)**
3. **Identyfikuj core entity + supporting entities**
4. **Analizuj information gain (nie kopiuj konkurencji)**
5. **Priorytetyzuj według business value**
6. **Buduj spójne internal linking (pillar ↔ clusters)**
7. **Aktualizuj klastry (przeciwdziałanie content decay)**

### ❌ DON'T:

1. **Nie twórz osobnych stron dla synonimów**
2. **Nie mieszaj intencji w jednym klastrze**
3. **Nie ignoruj SiteFocus (trzymaj się głównego tematu)**
4. **Nie kopiuj 1:1 struktury konkurencji**
5. **Nie twórz zbyt szerokich klastrów (topical dilution)**
6. **Nie twórz zbyt wąskich klastrów (content waste)**
7. **Nie zapominaj o encjach wspierających**

---

## 📚 Źródła i dalsze zasoby

**Encje:**
- Google Knowledge Graph
- Schema.org
- Wikidata

**Topical Authority:**
- Koray Tugberk's framework
- Google API Content Warehouse (leak)

**Query Fan-out:**
- Customer Journey Mapping
- SERP feature analysis

**Semantic Clustering:**
- Embeddings (OpenAI, Sentence Transformers)
- SERP Overlap Analysis

---

**Version:** 1.0 (2026-01-12)
**Maintained by:** Topic Cluster Agent
**Update frequency:** Quarterly
