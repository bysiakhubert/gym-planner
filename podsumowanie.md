<conversation_summary>
<decisions>
1.  **Grupa docelowa:** Aplikacja jest skierowana do użytkowników średniozaawansowanych, którzy są w stanie samodzielnie ocenić i dostosować wygenerowany plan.
2.  **Generowanie planu przez AI:** Użytkownik wypełnia formularz (cel, system treningowy, dni, długość cyklu, uwagi), na podstawie którego AI tworzy propozycję planu. Użytkownik może ją edytować, a następnie zaakceptować lub odrzucić.
3.  **Tworzenie i edycja planów:** W MVP tworzenie planów odbywa się przez prosty formularz, z elastyczną możliwością modyfikacji dni, ćwiczeń, serii itp.
4.  **Baza ćwiczeń:** Wersja MVP nie będzie zawierać wbudowanej bazy ćwiczeń; użytkownicy samodzielnie wpisują ich nazwy.
5.  **Uwierzytelnianie:** Logowanie odbywa się za pomocą adresu e-mail i hasła, z zaimplementowaną funkcją odzyskiwania hasła.
6.  **Widok treningu "na żywo":** Podczas treningu użytkownik widzi planowane wartości (ciężar, powtórzenia) i ma możliwość wpisania faktycznie osiągniętych wyników.
7.  **Minutnik przerw:** Uruchamiany jest manualnie za pomocą dedykowanego przycisku. Działa w tle i wysyła powiadomienia (dźwięk/wibracja).
8.  **Historia treningów:** Została włączona do zakresu MVP. Aplikacja będzie zapisywać historię wykonanych treningów w prostej, chronologicznej liście.
9.  **Progresja:** Po zakończeniu cyklu treningowego, AI może wygenerować plan na kolejny okres, uwzględniając historię poprzednich treningów w celu zasugerowania progresji. Użytkownik ma również opcję kontynuowania tego samego planu bez zmian.
10. **Monetyzacja:** Projekt nie przewiduje monetyzacji ani funkcji premium.
</decisions>

<matched_recommendations>
1.  **Skupienie na grupie docelowej:** Projekt będzie precyzyjnie targetowany w osoby średniozaawansowane, co upraszcza wymagania dotyczące interfejsu i "prowadzenia za rękę".
2.  **Klauzula bezpieczeństwa:** Aplikacja będzie zawierać informację (disclaimer), że użytkownik powinien mieć odpowiednią wiedzę do oceny planu AI.
3.  **Mierzalność sukcesu AI:** Wprowadzony zostanie mechanizm "Akceptuj" / "Odrzuć" po wygenerowaniu planu, co posłuży jako mierzalny wskaźnik jego trafności.
4.  **Uproszczona historia:** Widok historii będzie prostą, chronologiczną listą, co jest wystarczające dla MVP i pozwala na zbieranie danych do dalszego rozwoju.
5.  **Elastyczność progresji:** Zastosowanie ogólnego promptu dla AI, biorącego pod uwagę cel i historię, daje swobodę w sugerowaniu progresji, a opcja kontynuacji planu bez zmian daje użytkownikowi kontrolę.
6.  **Kontekst dla AI:** Pole "Uwagi" w formularzu będzie przekazywane bezpośrednio do AI, co pozwoli na dużą personalizację planów na podstawie szczegółowych wytycznych użytkownika.
7.  **Zarządzanie cyklami:** Dodanie pola "Długość cyklu treningowego" i etykiety z datą końcową przy planie w czytelny sposób organizuje długoterminowe planowanie.
8.  **Niezbędne minimum w UI:** Świadoma rezygnacja z takich funkcji jak kopiowanie planów, zaawansowane statystyki w podsumowaniu czy edycja historii, pozwala skupić się na kluczowej funkcjonalności w MVP.
</matched_recommendations>

<prd_planning_summary>
### Główne wymagania funkcjonalne produktu

1.  **System Użytkowników:** Rejestracja i logowanie za pomocą e-mail/hasło (Supabase Auth) wraz z mechanizmem resetowania hasła.
2.  **Moduł Planów Treningowych:**
    *   **Generowanie przez AI:** Formularz z polami: cel (hipertrofia, siła), system (PPL, FBW), dni treningowe, długość cyklu (np. w tygodniach) oraz pole "Uwagi" do personalizacji promptu.
    *   **Zarządzanie Planami:** Tworzenie planów od zera (przez formularz), elastyczna edycja, przeglądanie listy planów oznaczonych datą końca cyklu.
3.  **Moduł Realizacji Treningu:**
    *   **Widok "Treningu Dnia":** Interaktywny widok pozwalający na odznaczanie wykonanych serii oraz wpisywanie rzeczywistego ciężaru i liczby powtórzeń obok wartości planowanych.
    *   **Minutnik:** Manualnie uruchamiany stoper do mierzenia przerw między seriami, działający w tle.
4.  **Moduł Historii i Progresji:**
    *   **Historia Treningów:** Automatyczne zapisywanie każdej zakończonej sesji. Dostęp do chronologicznej listy historycznych treningów z podsumowaniem (plan vs wykonanie).
    *   **Automatyczna Progresja:** Funkcja generowania nowego planu na kolejny cykl, która wykorzystuje dane historyczne do zasugerowania zwiększonego ciężaru lub powtórzeń.

### Kluczowe historie użytkownika i ścieżki korzystania

*   **Generowanie i personalizacja planu:** Użytkownik loguje się, przechodzi do kreatora AI, wypełnia swoje preferencje, generuje plan, wprowadza drobne poprawki i akceptuje go, zapisując na swoim koncie.
*   **Realizacja treningu:** Użytkownik wybiera plan na dany dzień, rozpoczyna trening, a przy każdej serii wpisuje swoje wyniki i używa minutnika do przerw. Po ostatnim ćwiczeniu kończy sesję, która automatycznie zapisuje się w historii.
*   **Planowanie progresji:** Po zakończeniu kilkutygodniowego cyklu, użytkownik wybiera opcję "Generuj na kolejny okres". AI analizuje jego historię i proponuje nowy, trudniejszy plan. Alternatywnie, użytkownik kontynuuje stary plan.

### Ważne kryteria sukcesu i sposoby ich mierzenia

1.  **Szybkość tworzenia planu:** Użytkownik jest w stanie stworzyć lub wygenerować i zapisać kompletny plan treningowy w mniej niż 5 minut.
2.  **Użyteczność podczas treningu:** Użytkownik aktywnie korzysta z funkcji wpisywania wyników i minutnika w trakcie sesji.
3.  **Trafność propozycji AI:** Minimum 70% wygenerowanych przez AI planów jest akceptowanych przez użytkowników (kliknięcie przycisku "Zaakceptuj"), niezależnie od ilości wprowadzonych poprawek.

</prd_planning_summary>

<unresolved_issues>
*   **Projekt UI/UX:** Wymagane jest szczegółowe zaprojektowanie interfejsu użytkownika, zwłaszcza dla prostego formularza tworzenia planu oraz interaktywnego widoku "Treningu Dnia", aby zapewnić intuicyjność i szybkość obsługi.
*   **Struktura Danych:** Należy zdefiniować konkretną strukturę (schemat) dla historii treningów, aby zapewnić spójność danych dla mechanizmu progresji.
*   **Inżynieria Promptów:** Opracowanie precyzyjnych promptów dla AI (zarówno dla generowania początkowego, jak i progresji) będzie kluczowym zadaniem na etapie implementacji.
</unresolved_issues>
</conversation_summary>