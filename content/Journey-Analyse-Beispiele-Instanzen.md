# Beispiel: Notaufnahme und ambulante Behandlung – Instanzen-Analyse

Für unsere Beispiele von oben - **Beispiel: Notaufnahme und ambulante Behandlung**

- Ein Patient stürzt mit dem Fahrrad und hat starke Schmerzen am Unterarm.
  - Vorbedingung
- Er kommt in die Notaufnahme und wird aufgenommen.
  - Instanzen
  - Einrichtungskontakt - ID 1
    - .class: AMB
    - .type (Kontaktebene) = EK
    - (optional) .status = inProgress
  - Abteilungskontakt - ID 2
    - .class: AMB
    - .type (Kontaktebene) = AK
    - (optional) .serviceType = emergency
    - (optional) .status = inProgress
  - Versorgungsstellenkontakt
    - ❓
- Im Kontakt mit der Unfallchirurgin entsteht der Verdacht auf eine Unterarmfraktur.
  - Versorgungsstellenkontakt
    - ❓
- Der Patient erhält eine Überweisung in die Radiologie und wird dort geröntgt.
  - Abteilungskontakt - ID 3
    - .class: AMB
    - .type (Kontaktebene) = AK
    - (optional) .serviceType = ❓
    - (optional) .status = inProgress
  - Versorgungsstellenkontakt
    - ❓
- Anschließend kehrt er in die Notaufnahme zurück.
  - neuer AK oder AK mit ID 2 ❓
- Die Diagnose lautet: Unterarmbruch.
- Der Patient wird konservativ behandelt und entlassen.
