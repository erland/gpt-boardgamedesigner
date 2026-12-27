# Migreringsplan – GPT Byggaren 1.7.1

1. Inventera 1.6.33-kontraktet och befintliga fyra Skills.
2. Aktivera sjätte distributionsmålet (Claude Plugin), behåll domänfiler och deklarera explicit Skill-resursisolering.
3. Verifiera och installera originalmotorn 1.7.1; ingen separat projektspecifik motor.
4. Bygg sex distributioner och projekt-ZIP, kontrollera startskill och namn.
5. Uppdatera dokumentation, CI och filhygien; bevara historiska kontrakt och projektspecifika regressionstester.
6. Slutverifiera lint, paketering, G03-fixturer och distributioner. CI och funktionella värdtester är separata från lokal strukturell verifiering.

Nästa steg efter lokal verifiering: granska PR och CI, därefter testa de sex värdmiljöerna.
