# 

# Quadratic Voting:

**Frage:** Wie viele Tokens erhält jede stimmberechtigte Person pro Abstimmung und wovon ist die Anzahl abhängig?

**Antwort:** Wir starten damit, dass jede stimmberechtigte Person pro Abstimmung 100 Voting-Tokens erhält, unabhängig von der Anzahl offener Proposals.
-> evtl. zu späterem Zeitpunkt noch einmal durchdenken, ob die Anzahl der Tokens angepasst werden sollte, wenn es weniger Proposals oder weniger stimmberechtigte Personen gibt.

---

**Frage:** Wie berechnen sich die Token-Kosten der Votes? -  “3 Votes kosten 9 Tokens” od. “3 Votes kosten 14 Tokens”?

**Antwort:** Wir haben uns für Version Nr. 1 entschieden, da es sich bei dieser vermutlich um die originale Variante handelt, die als mathematisch optimal bewiesen wurde.

*Version Nr. 1:*

1. Stimme ≙ 1 Token → Gesamtkosten: 1 Token
2. Stimme ≙ 4 Tokens → Gesamtkosten: 4 Tokens
3. Stimme ≙ 9 Tokens → Gesamtkosten: 9 Tokens
4. Stimme ≙ 16 Token → Gesamtkosten: 16 Tokens
5. Stimme ≙ 25 Tokens → Gesamtkosten: 25 Tokens
6. Stimme ≙ 36 Tokens → Gesamtkosten: 36 Tokens
7. Stimme ≙ 49 Tokens → Gesamtkosten: 49 Tokens
8. Stimme ≙ 64 Tokens → Gesamtkosten: 64 Tokens
9. Stimme ≙ 81 Token → Gesamtkosten: 81 Tokens
10. Stimme ≙ 100 Tokens → Gesamtkosten: 100 Tokens

***Pro:*** Vermeintlich einfachere Rechnung (auch gut im Kopf möglich), wie viele Stimmen man auf neue/ andere proposals verteilen kann.

***Con:*** Will man nach der zunächst fertigen Verteilung der tokens doch noch etwas an seiner Wahl ändern, so ist die Umrechnung komplizierter, da eine Abhängigkeit besteht zu der Anzahl der Stimmen und man nicht “einfach” eine quadrierte Zahl subtrahieren kann (z. B.: Entfernung der siebten Stimme -> NICHT: xxx tokens - 7^7 tokens)
-> Wobei dies bei Version Nr. 2 auch nicht unbedingt einfacher ist

*Version Nr. 2:*

1. Stimme ≙ 1 Token + → Gesamtkosten: 1 Token
2. Stimme ≙ 4 Tokens + → Gesamtkosten: 5 Tokens
3. Stimme ≙ 9 Tokens + → Gesamtkosten: 14 Tokens
4. Stimme ≙ 16 Token + → Gesamtkosten: 30 Tokens
5. Stimme ≙ 25 Tokens + → Gesamtkosten: 55 Tokens
6. Stimme ≙ 36 Tokens + → Gesamtkosten: 91 Tokens
7. Stimme ≙ 49 Tokens + → Gesamtkosten: 140 Tokens
8. Stimme ≙ 64 Tokens + → Gesamtkosten: 204 Tokens
9. Stimme ≙ 81 Token + → Gesamtkosten: 285 Tokens
10. Stimme ≙ 100 Tokens + → Gesamtkosten: 385 Tokens

***Pro:*** Mehr Übersicht bei der Stimmabgabe
(Beispiel: die dritte Stimme kostet nun 9 tokens on top des bisherigen Betrags -> 3^3 und ist nicht abhängig von der vorherigen Anzahl der eingesetzten tokens - vs. die dritte Stimme ist abhängig von der zweiten und kostet nun 5 tokens mehr bzw. kostet die vierte Stimme 7 tokens on top.

***Con:*** Es fehlt bei 100 Gesamt-tokens die man besitzt eine einfacher Herführung, was die maximale Anzahl an Stimmen ist, die man auf ein proposal geben kann. Bei Version 1 ist dies 10, bei Version 2 ist dies 6 mit 9 übrigen tokens.

---
**Frage:** Für welche konkreten Anwendungsfälle macht die Verwendung von Quadratic Voting Systemen Sinn bzw. in welchen ist sie kontraproduktiv? (z. B. erst einer bestimmten Anzahl an stimmberechtigten Personen)

**Antwort:** ?

---
**Frage:** Oftmals wird Quadratic Voting so beschrieben, dass man sich Stimm-Tokens kaufen kann. Verfolgen wir auch dieses Modell des Quadratic Votings?

**Antwort:** Nein. Wir verfolgen das Modell, in dem jede stimmberechtigte Person einen festgesetzten und immer gleichen Satz einer virtuellen Währung (Stimm-Tokens) erhält und diese bei einer Wahl einsetzen kann, um die eigenen Präferenzen abzubilden.

---
**Frage:** Wie wird mit Sybil Attacks umgegangen (der Erstellung von Fake Profilen um einen Vorteil bei Abstimmungen zu haben)?

**Antwort:** anti-sybil identification software required! -> In unserem Fall Identifikation und Kontoerstellung ausschließlich mit Matrikelnummer. Dadurch sind Doppelungen ausgeschlossen!

Für weitere Details, siehe [diese Seite](https://wtfisqf.com/?grant=&grant=&grant=&grant=&match=1000).