# Liquiditäts-Dashboard FEG Metalltechnik: Ablauf eines Updates

Seite: https://sebeck089.github.io/Auftragspipeline/liquiditaet/ (Datei `liquiditaet/index.html` in diesem Repository, Zweig `main`).
Die Seite enthält die Zahlen der Liquiditätsplanung verschlüsselt, Passwort wie beim Dashboard Auftragspipeline.
Aktualisierung mit jedem Update der Liquiditätsplanung (Master im GF-Workfolder). In diesem Ordner liegen nur das Bauskript und die Vorlage.
Datenaufbereitung (`dash_daten.py`, `kapital_targo.py`, `targo_zins.json`) liegt im Bauskript-Ordner der Liquiditätsplanung im Datenraum, nicht hier.

## Schritte
1. Liquiditätsplanung wie gewohnt bauen (`update.py bau`), danach die LibreOffice-Werte `..._lo.xlsx` verwenden.
2. Daten: `python3 dash_daten.py --lo <FEG_Liquiditaetsplanung_Stand_..._lo.xlsx> --out liq_daten.json`. Die Ausgabe muss
   „Abweichungen Kapitaldienst/Plan 0“ melden, sonst stimmt die Aufteilung in Zins und Tilgung nicht mit dem Plan überein.
3. Seite: `LIQ_PASSWORT=… python3 liquiditaet/build/liq_build.py --daten liq_daten.json --out liquiditaet/index.html`
4. Nur `liquiditaet/index.html` (und bei Änderungen Vorlage und Bauskript) hochladen. `index.html` im Hauptordner und `bwa/` nie anfassen.

## Regeln
- Abgeschlossene Monate zeigen das Ist laut Qonto, ab dem laufenden Monat den Plan. Alle Beträge brutto.
- Personalzahlungen nur als Summe, keine Einzelzahlungen oder Namen.
- Zins und Tilgung: VR Bank laut Tilgungsplan bzw. Zinsanpassung, Targobank rechnerisch aus den Vertragskonditionen (als Annahme gekennzeichnet),
  Verkäuferdarlehen gestundete Zinsen mit der letzten Rate, Ablösen GEFA, AFL, Comco ohne Zinsanteil.

## Ergänzung 06.12.2026
- Neuer Reiter für den Serienkunden (INNIO): Daten aus innio_blatt.rechne() (innio.json), Schlüssel `innio` in liq_daten.json. Kundenname und Lieferantenname stehen nur in den verschlüsselten Daten, im Template stehen die Platzhalter {K} und {L}.
- Kapitaldienst: je Finanzierer eine Planposition, die Verträge tragen `name`. Targobank = Ablöse plus Anschlussdarlehen (Annahme 4 %), Zins, Tilgung und Restschuld stehen im Verwendungszweck der Zahlkalenderzeilen. targo_zins.json, kapital_targo.py und verschiebung.py werden nicht mehr gebraucht (verschiebung.json liefert noch die Restschuld der VR-Darlehen zum 30.11.2026).
