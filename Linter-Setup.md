Der tidyverse Styleguide ist sowohl im Styler, als auch im Lintr package standardmäßig implementiert. Wir können diese beiden packages also ohne größere Setup-Hürden verwenden. Der Lintr dient dabei zu Kontrolle des eigenen Codes, der Styler zum automatisierten nachjustieren.
1. Packages installieren: install.packages(c("styler", "lintr"))
2. Den lintr bzw styler aufrufen (Wichtig: Die Datei immer zuerst speichern, da sonst die letzte gespeicherte Version überprüft wird):

   a. über die Addins Schaltfläche in R Studio:

       i. Addins Schaltfläche in R Studio suchen 

       ![image](https://github.com/fgoepp/tp24-statistical-illusions/assets/140244580/5a642b87-0e6f-40a0-9ba9-bd7a79b8ecfb)

       ii. Lintr bzw Styler suchen und gewünschte Aktion aussuchen 

       ![image](https://github.com/fgoepp/tp24-statistical-illusions/assets/140244580/609e12c5-a99f-4747-97ef-dd95d0b1cbed)

   b. Befehle in der Konsole verwenden: 
* lintr:::addin_lint() fürs überprüfen des Stils des aktuellen Dokuments
* lintr:::addin_lint_package() fürs überprüfen des Stils des aktuellen Packages
* styler:::style_active_file() um das aktuelle Dokument nach dem Styleguide zu formatieren
* styler:::style_active_pkg() um das aktuelle Package nach dem Syleguide zu formatieren
* styler:::set_style_transformers() um den Stil anzupassen, auf dem der Styleguide basieren soll (Standard: tidyverse_style())


