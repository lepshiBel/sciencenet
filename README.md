# ScienceNet — Academic Research Network

Portal społecznościowy i repozytorium dla ludzi nauki zbudowane we **Vue 3**, **TypeScript**, **Pinia** oraz **Vue Router**.

## Funkcjonalności

- **Główna tablica publikacji i pełnotekstowe wyszukiwanie:** zwijany edytor z panelem szybkiego wstawiania (wzory, równania, tezy, bloki kodu) i trybem **Podglądu na żywo**, sortowanie (najnowsze, najpopularniejsze, najczęściej komentowane) oraz wyszukiwanie po tytułach, treści, autorach, tagach i prywatnych notatkach.
- **Kontrola własności i aktywność sieci:** edycja oraz usuwanie publikacji ograniczone wyłącznie do autora pracy (`Twoja praca`), w połączeniu z symulatorem aktywności społeczności naukowej (nowe komentarze, polecenia i preprinty).
- **Formatowanie naukowe treści:** bezpieczny parser bloków kodu (` ``` `), formuł matematycznych w linii (`$...$`) i blokowych (`$$...$$`) z obsługą indeksów i symboli greckich oraz wyróżnionych tez badawczych (`>`).
- **Taksonomia i profil badacza:** podział na *Artykuł badawczy*, *Przegląd*, *Preprint* oraz *Notatkę badawczą*, kategoryzacja według dziedzin nauki, interaktywne tagi (`#słowa-kluczowe`), karta podsumowania wybranego autora oraz wskaźniki naukometryczne (publikacje, cytowania, `h-index`).
- **Czytelnia badacza z kolekcjami i drukiem PDF:** pełnoekranowy tryb czytania z dyskusją naukową, funkcją **Drukuj / PDF** (`@media print`), sekcją *Powiązane publikacje*, prywatnymi notatkami badacza (`personalNote`) oraz kolekcjami w czytelni (`/saved`: *Wszystkie*, *Z notatkami*, *Moje publikacje* + filtr dziedzin).
- **Generator cytowań i archiwum (APA, BibTeX, JSON):** kopiowanie pojedynczych cytowań APA/BibTeX, zbiorczy eksport całej czytelni do pliku `.bib` oraz eksport/import bazy danych w formacie `.json`.
- **Motywy i responsywność (RWD):** tryb jasny i ciemny (*Light / Dark*), powiadomienia Toast z funkcją cofania usunięcia oraz 3-kolumnowy układ adaptujący się do urządzeń mobilnych.

## Uruchomienie projektu

1. **Zainstaluj zależności:**
   ```bash
   npm install
   ```

2. **Uruchom serwer deweloperski:**
   ```bash
   npm run dev
   ```

3. **Zbuduj wersję produkcyjną:**
   ```bash
   npm run build
   ```

<!-- REPO-AUDITOR:START -->
> Auto-updated by **RepoAuditor v3.0** on 2026-11-27.

## Overview

- **Primary Language:** Vue
- **Repository Health:** Grade C (60/100)
- **Total Scanned Files:** 30
- **Lines of Code (LOC):** 6210
- **Documentation / Comment Ratio:** 1.3%

## Detected Tech Stack & Dependencies

- **Tooling & Frameworks:** Node.js / npm, TypeScript, Vite, Vue
- **Manifest Packages:** @types/node (24.19.2), @vitejs/plugin-vue (6.0.10), @vue/tsconfig (0.9.1), pinia (4.1.0), typescript (6.0.3), vite (8.3.6), vue (3.5.44), vue-router (5.5.1), vue-tsc (3.3.14)

## Project Structure

```text
sciencenet/
├── public/
│   ├── _redirects
│   └── favicon.svg
├── src/
│   ├── assets/
│   │   └── main.css
│   ├── components/
│   │   ├── AppHeader.vue
│   │   ├── AppIcon.vue
│   │   ├── ArticleCard.vue
│   │   ├── ArticleForm.vue
│   │   ├── ArticleReaderModal.vue
│   │   ├── CitationModal.vue
│   │   ├── FieldFilterBar.vue
│   │   ├── PopularArticlesSidebar.vue
│   │   ├── RichTextRenderer.vue
│   │   ├── ToastContainer.vue
│   │   └── UserProfileSidebar.vue
│   ├── data/
│   │   └── mockArticles.ts
│   ├── router/
│   │   └── index.ts
│   ├── stores/
│   │   └── useArticleStore.ts
│   ├── types/
│   │   └── article.ts
│   ├── views/
│   │   ├── HomeView.vue
│   │   └── SavedView.vue
│   ├── App.vue
│   └── main.ts
├── .gitignore
├── index.html
├── package.json
├── README.md
├── tsconfig.app.json
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

## Language Breakdown

| Language | Files | Code Lines | Comment Lines | Share |
| :--- | :---: | :---: | :---: | :---: |
| Vue | 14 | 4889 | 54 | 78.7% |
| TypeScript | 6 | 1054 | 24 | 17.0% |
| CSS | 1 | 127 | 5 | 2.0% |
| JSON | 4 | 66 | 0 | 1.1% |
| Other | 3 | 32 | 0 | 0.5% |
| Markdown | 1 | 23 | 0 | 0.4% |
| HTML | 1 | 19 | 0 | 0.3% |

## Key Modules & Largest Files

- `src\components\ArticleReaderModal.vue` (Vue — 912 LOC)
- `src\stores\useArticleStore.ts` (TypeScript — 702 LOC)
- `src\components\ArticleForm.vue` (Vue — 629 LOC)
- `src\components\PopularArticlesSidebar.vue` (Vue — 494 LOC)
- `src\components\ArticleCard.vue` (Vue — 467 LOC)

## Quick Start

```bash
npm install
npm run dev
```
<!-- REPO-AUDITOR:END -->
