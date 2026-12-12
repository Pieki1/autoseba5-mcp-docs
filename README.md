# Autoseba5 MCP ReadOnly

**Wersja:** 0.1.0  
**Status:** przygotowanie wdrożenia produkcyjnego

## Cel aplikacji

Prywatna integracja przeznaczona wyłącznie do obsługi własnego konta firmowego Allegro. Aplikacja umożliwia analizę ofert części samochodowych z wykorzystaniem ChatGPT i protokołu MCP.

## Zakres funkcjonalny

- Pobieranie listy własnych ofert.
- Pobieranie szczegółowych danych ofert.
- Analiza cen, tytułów, opisów i parametrów.
- Przygotowywanie rekomendacji optymalizacji ofert.

Aplikacja nie umożliwia tworzenia, edytowania ani usuwania ofert.

## Autoryzacja

OAuth 2.0 Device Authorization Grant (device_code). Dostęp jest udzielany przez właściciela konta Allegro.

## Wymagane uprawnienia

| Scope | Zastosowanie |
|---|---|
| `allegro:api:sale:offers:read` | Odczyt danych własnych ofert |

## Bezpieczeństwo

- Lokalny serwer uruchamiany w środowisku Docker.
- Komunikacja z ChatGPT przez uwierzytelniony tunel OpenAI.
- Ograniczenie dostępnych narzędzi MCP.
- Blokada operacji modyfikujących dane Allegro.
- Weryfikacja uprawnień OAuth.
- Przechowywanie tokenów OAuth w pamięci procesu.
- Komunikacja z API Allegro przez HTTPS.

Dane ofert są przekazywane do ChatGPT w celu analizy. Dane uwierzytelniające nie są publikowane w repozytorium.

Integracja została przetestowana w środowisku Allegro Sandbox.

## Projekt bazowy

https://github.com/piotrlinski/allegro-open-mcp-server

## Kontakt techniczny

E-mail: jakub.piekarski01@outlook.com
