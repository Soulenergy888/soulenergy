# /capture [notiz] — Schnelle Notiz speichern

Nimm den Text nach `/capture` als Notiz-Inhalt.

Erstelle eine neue Datei in `inbox/` mit folgendem Format:

**Dateiname:** `inbox/YYYY-MM-DD-HH-MM-[kurzes-stichwort].md`
(Datum und Uhrzeit automatisch, Stichwort = erster aussagekräftiger Begriff aus der Notiz)

**Dateiinhalt:**
```
# [Stichwort]
Datum: [Datum + Uhrzeit]

[Notiz-Text, unverändert]
```

Bestätige danach kurz:
> ✓ Gespeichert: `inbox/[dateiname]`

Kein weiterer Kommentar nötig — nur speichern und bestätigen.

**Beispiel:**
`/capture Idee für Reel: Warum tiefes Atmen manchmal schlimmer macht`
→ Speichert sofort als `inbox/2026-05-02-14-33-reel-idee.md`
