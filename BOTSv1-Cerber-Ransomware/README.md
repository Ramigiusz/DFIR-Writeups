# Raport DFIR i Incident Response - Cerber Ransomware

## O projekcie
Niniejsze repozytorium zawiera kompleksowy raport z analizy śledczej (Digital Forensics and Incident Response) oparty na zestawie danych **Splunk Boss of the SOC (BOTS) v1**. Głównym celem projektu było prześledzenie, zbadanie i udokumentowanie pełnego cyklu życia infekcji ransomware (Cerber) z wykorzystaniem telemetrii z systemu SIEM.

Raport został napisany w języku polskim i ustrukturyzowany tak, aby w pełni symulować rzeczywisty dokument z incydentu bezpieczeństwa (Enterprise Incident Report). Zachowano w nim standardy branżowe oraz precyzyjne mapowanie do matrycy **MITRE ATT&CK**.

## Wykorzystane narzędzia i technologie
* **SIEM:** Splunk Enterprise
* **Telemetria:** Windows Sysmon (Event ID 1, 2, 3, 5, 7), Logi Rejestru Windows
* **Framework:** MITRE ATT&CK
* **Kluczowe zagadnienia:** Threat Hunting, Analiza Behawioralna Malware, Process Hollowing, Analiza ruchu C2, Eskalacja uprawnień (Privilege Escalation).

## Główne punkty łańcucha ataku (Kill Chain)
Dzięki korelacji logów i precyzyjnej budowie osi czasu (Timeline), udało się zrekonstruować pełną ścieżkę ataku:
1. **Początkowy dostęp (Initial Access):** Inżynieria społeczna / USB Baiting (`T1091`) prowadzące do wykonania złośliwego makra w pliku Word (`T1204.002`).
2. **Wykonanie (Execution):** Wykorzystanie natywnych narzędzi systemowych (LOLBins: `cmd.exe`, `wscript.exe`) do zrzucenia i uruchomienia zaciemnionego skryptu VBS (`T1059`).
3. **Unikanie obrony (Defense Evasion):**
   * Zaawansowane wstrzykiwanie kodu w pamięci **Process Hollowing / Injection** (`T1055.012`) w celu ukrycia złośliwego ładunku pod maską systemowego procesu `osk.exe`.
   * **Timestomping** (`T1070.006`) oraz **Self-Deletion** (`T1070.004`) w celu zatarcia śladów kryminalistycznych na dysku zaraz po ataku.
4. **Wpływ (Impact):**
   * Zablokowanie mechanizmów odzyskiwania systemu Windows za pomocą narzędzi `vssadmin` oraz `bcdedit` (`T1490`).
   * Masowe szyfrowanie plików (`T1486`) połączone z agresywnym omiataniem podsieci (UDP Subnet Sweeping - `T1568.002`) na porcie `6892` w celu komunikacji z infrastrukturą C2.

## Pełny Raport
Pełny raport techniczny (w formacie PDF) zawiera Podsumowanie Wykonawcze (Executive Summary), dogłębną Analizę Techniczną (IoC, TTP), kryminalistyczną Oś Czasu (Timeline) oraz Rekomendacje Poincydentalne.

🔗 **[Przeczytaj pełny raport DFIR tutaj (PDF)](https://github.com/Ramigiusz/DFIR-Writeups/blob/main/BOTSv1-Cerber-Ransomware/Raport%20z%20Incydentu%20Bezpiecze%C5%84stwa%20-%20Infekcja%20Ransomware%20Cerber.pdf)**

---
*Uwaga: Ten projekt został stworzony w celach edukacyjnych oraz jako element praktycznych przygotowań do certyfikacji CDSA (Certified Digital Forensics & Incident Response Analyst) od HackTheBox.*
