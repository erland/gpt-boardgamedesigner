# Migrering till GPT Byggaren 1.7.1

Källrevision: a70a5b3037d7c22f3520d14b976680659b5cac0c (release 1.2.5). Nästa projektversion 1.3.0 väljs för det nya distributionsmålet.

- Samtliga fyra befintliga Skill-källor, core, ursprunglig instruktion och 15 domänfiler bevarade byte-identiskt.
- Canonical build upgrade: runtime target contract 2, sex runtime-mål. Skill-resurser avgränsas enligt redan deklarerade referenser. Det äldre Skill-schemat kompletteras med `resource_policy: explicit` eftersom 1.7.1-motorn kräver detta i leveransvalidatorn.
- Claude Plugin använder projekt-ID utan gpt-prefix och har automatiskt skapad startskill med fyra specialistkommandon.
- Ingen egen projektspecifik Engine. Alla Python-kandidater är bygg-/test-/valideringskod, inte runtimeverktyg.
- Behåller OpenCode-finalisering: originalmotorn projicerar allt beteende i AGENTS.md; befintlig projektspecifik finalisering separerar core och Skill-hänvisningar och uppdaterar integritetshashar. Befintliga G01/G03-tester utökas till Claude Plugin.
- Äldre Builder-kontrakt, testprotokoll och kunskapsmirror bevaras för spårbarhet. Aktiva instruktioner, status och releaseprocess finns i README, PROJECT, STATUS, utvecklingsplanen och gpt-project.yaml. Ingen obekräftad radering av projektkod.

## Verifiering
Originalmotor: självtest, integritet och smoke build PASS (63 filer, 7 ZIP). Lokal kanonisk lint PASS med 16 icke-blockerande duplikatvarningar för historiska speglingar. Kanonisk bygg- och distributionsvalidering, aktuell leveransvalidator, modulär innehållskontroll, G03 (4 tester), offline G01/G03-preflight och startskill-kontroller PASS. Faktiska värdmiljötester och GitHub CI kvarstår; hostparitet ej verifierad. Inte ett releasegodkännande.
