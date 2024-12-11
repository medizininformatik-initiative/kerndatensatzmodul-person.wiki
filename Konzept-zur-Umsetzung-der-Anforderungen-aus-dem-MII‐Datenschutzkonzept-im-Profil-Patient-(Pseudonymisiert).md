MII-Datenschutzkonzept: https://www.medizininformatik-initiative.de/sites/default/files/2022-03/MII-Datenschutzkonzept_v1.0.pdf
 
## 5.1.1 Medizinische Daten (MDAT)

### Geburtsdatum

Formulierung: 
“_Aus dem Modul Person werden allerdings das Geburtsdatum auf das Quartal und Jahr vergröbert,…_”

Betrifft: \
Ressourcentyp: [Patient](https://hl7.org/fhir/R4/patient.html) \
Element: `Patient.birthDate` \
Datentyp: [date](https://hl7.org/fhir/R4/datatypes.html#date) \
Regex: `([0-9]([0-9]([0-9][1-9]|[1-9]0)|[1-9]00)|[1-9]000)(-(0[1-9]|1[0-2])(-(0[1-9]|[1-2][0-9]|3[0-1]))?)?`

Im FHIR-Standard kann das Element `Patient.birthDate` einen Wert im Format eines Datums oder eines Teildatums annehmen (z. B. nur Jahr oder nur Jahr und Monat).
Das Format ist `JJJJ`, `JJJJ-MM`, oder `JJJJ-MM-TT`. Folgende Werte sind valide Datumsangaben:
* 2018 
* 1973-06 
* 1967-05-25 

Mögliche Umsetzung des Datenschutzkonzeptes (Beispieldatum 1967-05-25):

**Variante 1**:
- Das Jahr wird beibehalten -> 1967
- Der Monat wird auf den ersten Monat des Quartals abgerundet: -> 04
    - Quartal 1: 01
    - Quartal 2: 04
    - Quartal 3: 07
    - Quartal 4: 10
- Der Tag wird verworfen. 
- Es sind nur exakt siebenstellige Datumsangaben erlaubt.
- Input: 1967-05-25 
- Output: 1967-04
- Regex: `([0-9]{4})-(01|04|07|10)`

**Variante 2**:
- Das Jahr wird beibehalten -> 1967
- Der Monat wird auf den ersten Monat des Quartals abgerundet: -> 04
    - Quartal 1: 01
    - Quartal 2: 04
    - Quartal 3: 07
    - Quartal 4: 10
- Der Tag wird auf den ersten des Monats abgerundet. 
- Es sind nur exakt zehnstellige Datumsangaben erlaubt.
- Input: 1967-05-25 
- Output: 1967-04-01
- Regex: `([0-9]{4})-(01|04|07|10)-(01)`

**Variante 3**:
- Das Jahr wird beibehalten -> 1967
- Der Monat wird auf den ersten Monat des Quartals abgerundet: -> 04
    - Quartal 1: 01
    - Quartal 2: 04
    - Quartal 3: 07
    - Quartal 4: 10
- Angabe des Tags ist optional. 
- Der Tag wird auf den ersten des Monats abgerundet, wenn vorhanden.
- Es sind nur entweder siebenstellige oder zehnstellige Datumsangaben erlaubt.
- Input: 1967-05-25 
- Output: 1967-04 oder 1967-04-01
- Regex: `([0-9]{4})-(01|04|07|10)(-(01))?`

**Variante 4**:
- Das Jahr wird beibehalten -> 1967
- Angabe des Monats ist optional.
- Der Monat wird auf den ersten Monat des Quartals abgerundet, wenn vorhanden: -> 04
    - Quartal 1: 01
    - Quartal 2: 04
    - Quartal 3: 07
    - Quartal 4: 10
- Angabe des Tags ist optional. 
- Der Tag wird auf den ersten des Monats abgerundet, wenn vorhanden.
- Es sind entweder vierstellige, siebenstellige oder zehnstellige Datumsangaben erlaubt.
- Input: 1967-05-25 
- Output: 1967 oder 1967-04 oder 1967-04-01
- Regex: `([0-9]{4})(-(01|04|07|10)(-01)?)?`

### Vergleich der Varianten

| **Variante** | **Input**     | **Output**   | **Erklärung**                                          | **Regex**                       |
|--------------|---------------|--------------|-------------------------------------------------------|----------------------------------|
| **1**        | `1967-05-25`  | `1967-04`    | Jahr bleibt, Monat auf Quartalsbeginn, Tag verworfen. | `([0-9]{4})-(01|04|07|10)`      |
| **2**        | `1967-05-25`  | `1967-04-01` | Jahr bleibt, Monat auf Quartalsbeginn, Tag auf `01`.  | `([0-9]{4})-(01|04|07|10)-(01)` |
| **3**        | `1967-05-25`  | `1967-04`    | Jahr bleibt, Monat auf Quartalsbeginn, Tag optional.  | `([0-9]{4})-(01|04|07|10)(-(01))?` |
|              | `1967-05-25`  | `1967-04-01` |                                                       |                                  |
| **4**        | `1967-05-25`  | `1967`       | Jahr bleibt, Monat und Tag optional.                 | `([0-9]{4})(-(01|04|07|10)(-01)?)?` |
|              | `1967-05-25`  | `1967-04`    |                                                       |                                  |
|              | `1967-05-25`  | `1967-04-01` |                                                       |                                  |
