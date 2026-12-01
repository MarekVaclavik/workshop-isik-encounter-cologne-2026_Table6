<img align="right" width="250" src="https://raw.githubusercontent.com/gematik/gematik.github.io/master/Gematik_Logo_Flag_With_Background.png"/> <br/>

  
# Workshop ISiK - Encounter Cologne (2026)

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
       <ul>
        <li><a href="#release-notes">Release Notes</a></li>
      </ul>
	</li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
  </ol>
</details>

## About The Project
<!-- add your own text here -->

## Ziel und Kontext

In diesem Workshop betrachten wir Versorgungssituationen als Patient Journeys und untersuchen, wie die darin vorkommenden Kontakte und Encounter-Instanzen fachlich beschrieben und im Informationsmodell abgebildet werden können.

Der Workshop baut auf dem [Zielbild für das Encounter-/Fallmodell 2027](https://github.com/gematik/spec-ISiK-Basismodul/blob/main-stufe-6/Material/Basis/Zielbild-Encounter-Fallmodell-2027.md) sowie auf relevanten Ergebnissen vorausgegangener Arbeitsgruppen auf. Der Fokus liegt auf den Inhalten, die für die gemeinsame Arbeit an den Journeys und die anschließende Betrachtung des Informationsmodells benötigt werden.

Die konkreten Workshop-Termine und -Rahmenbedingungen sind den jeweils bereitgestellten Unterlagen zu entnehmen.

## Arbeitsweise

Der Workshop beginnt mit einer kurzen Einführung in Ziel, Ablauf und Arbeitsregeln. Die Zusammensetzung der Gruppe wird durch Handmeldungen erfasst, statt eine Vorstellungsrunde durchzuführen.

Anschließend werden vorbereitete Versorgungsszenarien als Beispiele betrachtet. Die Teilnehmenden sammeln in Kleingruppen weitere konkrete Versorgungssituationen, insbesondere solche mit prozessualen oder strukturellen Abweichungen. Szenarien werden zunächst einzeln festgehalten und nicht vorzeitig in Kategorien eingeordnet.

Ausgewählte Journeys werden als Abfolge von Versorgungsschritten, Ereignissen, Kontakten und Übergängen beschrieben. Die Journey dient der fachlichen Betrachtung des Versorgungsgeschehens; sie steht nicht primär für eine subjektive Patientenerfahrung.

## Journeys und Encounter-Instanzen

Die Teilnehmenden stellen die ausgewählten Journey-Skizzen vor und ergänzen sie in Kleingruppen. Für definierte, diskrete Schritte wird betrachtet, wann eine Encounter-Instanz angelegt wird.

Im Informationsmodell werden insbesondere `.class` und `type`-Kontaktebene berücksichtigt. `type`-Kontaktart und weitere Elemente können bei Bedarf einbezogen werden.

Bei der weiteren Betrachtung werden Zuordnungen zu Einrichtungskontakt, Abteilungskontakt oder Versorgungsstellenkontakt geprüft. Standort und Organisation werden mitbetrachtet; Diagnose und Prozedur werden einbezogen, wenn sie für den jeweiligen Schritt relevant sind.

Eine mögliche Vermengung von Organisationsstruktur und Standort im Hierarchiemodell wird als zu prüfende Hypothese behandelt, nicht als feststehendes Ergebnis.

## Dokumentation

Im Repository werden die erarbeiteten Versorgungsszenarien und Journey-Skizzen sowie Zuordnungsversuche, Beobachtungen und offene Fragen festgehalten. Dazu gehören insbesondere:

- Journey-Schritte, Ereignisse, Kontakte und Übergänge
- Zuordnungen zu Kontaktebenen und gegebenenfalls Kontaktarten
- unklare oder nicht eindeutige Zuordnungen
- Begriffs- und Abgrenzungsfragen
- fehlende Informationen und Unsicherheiten
- mögliche Modellierungsimplikationen

Die zentrale Gesamtdokumentation erfolgt in [output.md](output.md). Ergänzende Unterlagen und Arbeitsmaterialien werden im Ordner [content/](content/) abgelegt. Jede Teilnehmergruppe dokumentiert ihre Beiträge im jeweils eigenen Ordner ([Teilnehmergruppe-01](Teilnehmergruppe-01/README.md), [Teilnehmergruppe-02](Teilnehmergruppe-02/README.md), [Teilnehmergruppe-03](Teilnehmergruppe-03/README.md), [Teilnehmergruppe-04](Teilnehmergruppe-04/README.md), [Teilnehmergruppe-05](Teilnehmergruppe-05/README.md), [Teilnehmergruppe-06](Teilnehmergruppe-06/README.md), [Teilnehmergruppe-07](Teilnehmergruppe-07/README.md), [Teilnehmergruppe-08](Teilnehmergruppe-08/README.md), [Teilnehmergruppe-09](Teilnehmergruppe-09/README.md), [Teilnehmergruppe-10](Teilnehmergruppe-10/README.md)).

## Clustering der Szenarien

Ähnliche Situationen werden durch eine moderierende Person parallel zur Kleingruppenarbeit gruppiert; die Gemeinsamkeiten der Cluster werden beschrieben. Das Clustern ist keine Aufgabe der Teilnehmenden und kein eigener Arbeitsauftrag.

## Ergebnisse und nächste Schritte

Die Workshop-Ergebnisse bilden einen gemeinsamen Arbeitsstand und eine strukturierte Sammlung fachlicher Bedarfe, offener Fragen und möglicher Modellierungsimplikationen. Sie dienen der weiteren fachlichen und spezifikatorischen Diskussion.

Im Workshop wird keine Spezifikationsentscheidung und keine unmittelbare Änderung am Informationsmodell erzwungen. Offene Fragen dürfen ausdrücklich offenbleiben und werden für die weitere Bearbeitung dokumentiert.

## Offene Angaben

Folgende Angaben sind in den verfügbaren Informationen nicht abschließend festgelegt und werden bei Bedarf ergänzt:

- konkreter Termin und Ort
- Namen oder Zuordnung der Teilnehmenden
- Zuständigkeiten für die weitere Bearbeitung

## Contributing
<!-- If you use a .github-folder, you need to change your link here! -->
If you want to contribute, please check our [CONTRIBUTING.md](./CONTRIBUTING.md). 

## License

Copyright 2025 gematik GmbH

Apache License, Version 2.0

See the [LICENSE](./LICENSE) for the specific language governing permissions and limitations under the License

## Additional Notes and Disclaimer from gematik GmbH

1. Copyright notice: Each published work result is accompanied by an explicit statement of the license conditions for use. These are regularly typical conditions in connection with open source or free software. Programs described/provided/linked here are free software, unless otherwise stated.
2. Permission notice: Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
    1. The copyright notice (Item 1) and the permission notice (Item 2) shall be included in all copies or substantial portions of the Software.
    2. The software is provided "as is" without warranty of any kind, either express or implied, including, but not limited to, the warranties of fitness for a particular purpose, merchantability, and/or non-infringement. The authors or copyright holders shall not be liable in any manner whatsoever for any damages or other claims arising from, out of or in connection with the software or the use or other dealings with the software, whether in an action of contract, tort, or otherwise.
    3. The software is the result of research and development activities, therefore not necessarily quality assured and without the character of a liable product. For this reason, gematik does not provide any support or other user assistance (unless otherwise stated in individual cases and without justification of a legal obligation). Furthermore, there is no claim to further development and adaptation of the results to a more current state of the art.
3. Gematik may remove published results temporarily or permanently from the place of publication at any time without prior notice or justification.
4. Please note: Parts of this code may have been generated using AI-supported technology. Please take this into account, especially when troubleshooting, for security analyses and possible adjustments.

## Contact

**Team Data – ISiK and ISiP**

For issues and requests please refer to: 
https://service.gematik.de/servicedesk/customer/portal/16 