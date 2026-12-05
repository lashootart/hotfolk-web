# Fotka mesiaca – hlasovanie

## Ako je to nastavené
- Tabuľka **HOTFOLK hlasovanie** na Google Drive (účet lashoot.art@gmail.com) – hlasy sa zapisujú do hárka **Hlasy** (čas, kolo, fotka, meno, e-mail, jazyk, súhlas). Tabuľku nikomu nezdieľaj – sú v nej e-maily.
- Samostatný projekt **HOTFOLK hlasovanie** na script.google.com (`hlasovanie.gs`), nasadený ako webová aplikácia (Spustiť ako: Ja, Prístup: Ktokoľvek). Do tabuľky píše cez `SHEET_ID` v kóde.
- URL nasadenia (`.../exec`) je v `src/content.py` → `VOTE_API`.

## Žrebovanie
V Apps Scripte vyber hore funkciu **vyzrebuj** a klikni **Spustiť**. Kolo je v kóde (`const round`), uprav podľa potreby. Výhercu uvidíš v **Záznam o vykonaní**.

## Nové kolo
Pošli Claudovi 3 fotky, popisky a dátum konca kola – zmení sa `VOTE` v `src/content.py` (round, end, draw_by, end_txt, month, mená fotiek) a fotky `site/assets/img/vote-1..3.jpg`. Skript ani tabuľku meniť netreba.

## Keď sa mení kód skriptu
Po úprave `hlasovanie.gs` ho treba vložiť aj do projektu na script.google.com a dať **Nasadiť → Spravovať nasadenia → ceruzka → Verzia: Nová verzia → Nasadiť**. URL zostáva rovnaká.
