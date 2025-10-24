# Aplikacja - GymPlanner (MVP)

### Główny problem

Planowanie i prowadzenie treningów siłowych często odbywa się w notatnikach lub arkuszach kalkulacyjnych, co utrudnia śledzenie postępów, kontrolę przerw i systematyczność. Brakuje prostego narzędzia, które pozwalałoby zarówno zaplanować trening, jak i realizować go w praktyce – z możliwością zaznaczania wykonanych serii i korzystania z minutnika przerw.

---

### Najmniejszy zestaw funkcjonalności

* Tworzenie planów treningowych (dni, ćwiczenia, liczba serii, powtórzeń, długość przerw)
* Przeglądanie i edycja zapisanych planów
* Widok „Treningu dnia” umożliwiający:

  * zaznaczanie wykonanych serii,
  * uruchamianie minutnika przerw między seriami
* Prosty system kont użytkowników (Supabase Auth) do przechowywania planów
* Integracja z AI umożliwiająca wygenerowanie propozycji planu treningowego na podstawie opisu celu, preferencji i dostępnego czasu
* Historia wykonanych treningów

---

### Co NIE wchodzi w zakres MVP

* Zaawansowane statystyki i analiza postępów treningowych
* Import/eksport planów w różnych formatach (PDF, CSV, itp.)
* Współdzielenie planów między użytkownikami
* Aplikacja mobilna (MVP dostępne tylko w przeglądarce, responsywny layout)
* Integracje z urządzeniami fitness lub smartwatchami

---

### Kryteria sukcesu

* Użytkownik może w mniej niż 5 minut stworzyć własny plan treningowy i zapisać go w bazie
* Użytkownik może w trakcie treningu odznaczyć wykonane serie i korzystać z minutnika przerw
* Minimum 70% wygenerowanych planów AI wymaga jedynie drobnych poprawek przed zapisaniem
