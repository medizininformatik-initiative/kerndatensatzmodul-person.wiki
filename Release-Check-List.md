Die nachfolgenden Schritte sollten eingehalten werden um ein neues Release des Kerndatensatzmoduls 'Person' zu veröffentlichen:

## Release Branch erstellen

[] Es muss sichergestellt werden, dass der lokale develop Branch die letzten Änderungen enthält und keine ausstehenden Änderungen existieren.
[] Ein Release Branch sollte erstellt werden. Namenskonvention: release/vX.X.X
   - [] Falls das Update inhaltliche Änderungen (d.h. Änderungen die auch Auswirkungen auf das ArtDecor Model haben) an den FHIR Profilen enthält ist die Minor Version der Versionsnummer zu erhöhen
   - [] Falls das Update rein technische Korrekturen an den FHIR Profilen enthält ist die Patch Version der Versionsnummer zu erhöhen

## Dependency Checks

[] Im jeweiligen Modul auf Simplifier ist zu überprüfen ob alle Dependencies in der aktuellen Version vorliegen. Es ist zu beachten, dass nicht alle Dependencies alte Versionen auf "deprecated" setzen. Die Dependencies sollten manuell nochmals überprüft werden.

[] Die Dependencies und die Versionsnummer sind manuell in GitHub im Release Branch in package.json anzupassen

## Validation Checks

[] Nach dem Veröffentlichen des Release Branches ist ein Pull Request gegen den aktuellen Master Branch des Moduls in GitHub zu erstellen.

[] Alle Validation Checks müssen erfolgreich durchlaufen werden

[] Ein Review des Pull Requests für den Release Branch muss durch min. eine zweite Person bestätigt werden

[] Merge Release Branch in den Master Branch

[] Es ist sicherzustellen, dass alle Änderungen in Simplifier synchronisiert wurden. Andernfalls ist ein Re-Import in Simplifier anzustoßen.

## Simplifier Package Management