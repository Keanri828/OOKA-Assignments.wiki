## Fragen
0. Zum Port: Nach der Literatur wird dieser oft als eigene Klasse realisiert, mit der zugehörigen Klasse (für die sie die Schnittstelle liefert) erstellt und gelöscht wird. Verstehe ich das richtig, dass HotelRetrieval nicht bereits die Port-Klasse ist? Wie gehe ich die Abhängigkeit zwischen beiden Klassen am besten an? Streng genommen müsste das Port-Objekt beim Zerstören des zugehörigen internen Objektes ebenfalls zerstört werden, aber solange ein externes Objekt die Referenz auf den Port besitzt, wird dieser nicht vom Garbage Collector erfasst. Oder sollen wir diese Mechanik nicht berücksichtigen? Gibt es beim Pattern nur eine richtige Antwort oder kann (sofern die Argumentation stimmt) auch ein anderes Pattern infrage kommen?

1. Hotel-Klasse: Ist die Zahl die ID?

2. Was soll ein *rudimentärer* Cache denn leisten?

3. (Falls die Ports als eigene Klasse implementiert werden) Darf die Fehlerbehandlung denn im Port stattfinden?

4. Ist es legitim, das Logging durch die verschiedenen Port-Klassen zu realisieren? Soll in die Konsole oder in eine Datei geloggt werden?

Tests? Nur die äußere Funktionalität durch den externen Client oder auch andere?