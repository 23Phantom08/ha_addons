# Changelog

## 1.1.0

- Deutlich weniger Last: Add-ons, Integrationen, Automationen, Fehler-Log und Version nur noch alle 5 Minuten statt bei jedem Takt
- Live-Werte standardmäßig alle 10 s (vorher 5 s), Bereich 5–3600 s
- Supervisor- und HA-API über den Unix-Socket (kein veralteter TCP-Zugriff mehr), Fallback auf Token
- Basis-Image 22.0.0, keine Sonderrechte (SYS_ADMIN/SYS_RAWIO) mehr nötig
- armv7 entfernt (vom Basis-Image nicht mehr unterstützt)
- Unbenutzte `script.js` entfernt

## 1.0.0

- Erste Version
