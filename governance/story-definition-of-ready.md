# CARMA: obligatoriska intagskrav för stories

Detta är en **hård Definition of Ready** för produkt-, test-, dokumentations-, integrations- och driftstories inom CARMA. Saknat eller oprövat underlag innebär **inte redo för intag**. En Jira-rubrik, en checklista eller en övergripande design ersätter inte en körbar runbook. För pågående arbete kompletteras saknade delar före nästa ändring av styrning eller driftsättning. Historiska QC- och stängningsbeslut skrivs inte om.

## Grind före intag

- **Värde och omfattning:** Jira-ID, epic/aktivitet, föregångare och ansvarig roll. Mätbart utfall, skäl och explicit avgränsning.
- **Leverans:** ett självständigt verifierbart steg. Aktivt arbete inklusive dokumentation, körprov och insamling av bevis till QC ska vara **strikt under 3 timmar**. Dela större story i nyttiga leveranser; ange beroenden och vad som fortfarande är blockerat. Redovisa kalenderväntan (t.ex. observationsfönster) separat. Skattning är inte mätning.
- **Särskilda kontroller:** egna mätbara acceptanskriterier (AC) och separat Definition of Done. Minst ett positivt prov och de negativa/felfall som krävs för att visa vad som förhindras. Ange revisionsbundet bevis för varje AC.
- **Körbar Markdown-runbook:** checkas in eller länkas från storyn med revisionsbeständig länk. Exakt källa, mål, roll, version, förutsättningar, kommandon eller operatörssteg, förväntat resultat och bevisfil, stoppvillkor, återgång och kontrollerad återläsning. En felande kontroll stoppar följande steg.
- **Oberoende QC och leverans:** namnge beviskedjan från källa → QC på samma kandidat → godkänd leveransväg → verifiering av vad som faktiskt levererades → stängning. För en ren design eller utredning verifieras beslut eller artefakt på dess riktiga plats; produktionsdeploy märks som ej tillämplig med motivering.

## Hårda stopp för konfiguration och QC

- **Inga hårdkodade miljövärden, trösklar eller policyförval.** Miljöberoende värden, anläggnings- och entitets-ID:n, säkerhets- och beslutströsklar och policyförval läses från uttrycklig, versionsstyrd och validerad konfiguration, inte från programkod, scripts eller ett dolt reservvärde. Referera till godkänd konfigurationskälla i runbooken; värden som inte får publiceras binds internt. Saknad eller ogiltig obligatorisk konfiguration stoppar åtgärden enligt gällande säkerhetspolicy. Syntetiska värden i testdata får inte återanvändas som driftförval.
- **Felfri och fullständig QC.** Alla obligatoriska prov måste vara körda och godkända. Fel, överhoppade/avbrutna/ofullständiga prov eller saknade revisionsbundna bevis innebär stopp. Inga nya undantag, försämrade krav eller förtäckta genvägar för att få grönt. Oberoende QC gäller exakt kandidat-SHA och leveransartefakt; en reviderad kandidat ska granskas på nytt. Grön CI ersätter inte oberoende QC. Saknat PASS innebär ingen leverans eller stängning.

- **Rätta även bekräftade fel utanför storyns omfång.** Ett sådant fel avfärdas inte som ovidkommande. Dokumentera det med bevis och länka vid behov en egen avgränsad rättning som genomgår normal QC. Ett fel i ett obligatoriskt prov blockerar storyns PASS även om felet fanns före ändringen eller ligger utanför storyn. Efter rättning körs hela den obligatoriska provsviten på exakt den nya leveranskandidaten; först därefter kan oberoende QC godkänna den. Hoppa inte över prov och dölj, mildra eller kringgå inte grinden.

## Runbookmall (kopiera till story eller länkad fil)

| Fält | Fyll i före intag |
| --- | --- |
| Källa och kandidat | Auktoritativt repo, gren och bas-SHA; exakt kandidat-SHA och artefaktdigest registreras vid handoff. |
| Mål och roll | Exakt avgränsat testmål, miljöklass (syntetisk, simulerad, skugga eller drift), tillåten roll samt versionslåsta verktyg. Skyddade värden binds i godkänd intern dokumentation. |
| Utgångsläge | Verifiera källa och validering för konfiguration, mål, att data är tillåtna och vilka beroenden/invarianter som gäller. Ange vilken observation som stoppar. |
| Steg 01…n | Varje rad: **var/roll → exakt kommando eller handgrepp → kontroll/returkod → bevisplats → vid fel**. Skriv platsspecifika värden endast där de får lagras, inte i öppen kod eller PR. |
| AC → prov | Identifiera normalfall, bortfall/orimligt eller för gammalt mätvärde och övriga relevanta fel. För varje prov: förväntat och observerat resultat, version, tid och sanerat bevis. |
| Återgång | Namnge tidigare revision/artefakt, hur återgång verifieras, vad som endast driftrollen får göra och vad som händer om återgång misslyckas. Vid rent läsande/designsteg: inga bestående ändringar, artefakt kan återtas utan driftpåverkan. |
| QC / verifiering / DoD | Länka signerat/registrerat QC-utfall för samma kandidat, bevis på levererad revision och ett konkret slutkriterium innan ärendet stängs. |

### CARMA:s stoppgränser

- Styrande energilagar, säkerhetsgränser och dokumenterade hårdvaruskydd gäller oförändrat. En story, detta dokument eller en grön CI ger inte mandat att skriva till en anläggning, återaktivera en integration, ändra skyddsgränser eller starta en ny site.
- Börja med syntetisk mätdata, mockade adaptrar eller annan godkänd isolering. Verifiera avsaknad av skrivningar till riktiga aktuatorer. Körning i skuggläge och liveprov är separata; skuggläge får inte skriva. Om en story behöver verklig verifiering, bind tillåtet driftfönster, driftansvarig, godkännanden, stoppvillkor och återgång före live-steget. Använd inte utrustning i drift för att framkalla ett fel.
- Fasgräns, SoC-, pris-, temperaturskydd och andra tillämpliga kontroller prövas i den säkra miljön enligt storyns risk. Skriv aldrig kundidentifierare, anläggningsnamn, interna entiteter, autentiseringsuppgifter eller rå driftslogg i öppen PR eller öppna testfixturer.
- Fastställ rätt repo och ref via källan till arbetet. Anta inte att en spegel eller en annan CARMA-komponent innehåller samma revision eller testgrind. Vid konflikt eller saknad källa: dokumentera saknat bevis, stoppa och eskalera till ansvarig. Märk inget PASS utifrån en annan miljö.
- Ändra inte deploypolicy, QC-profil eller befintliga säkerhetsgrindar med denna mall. Den förtydligar intag och bevis; ingen körning eller driftsättning ingår i denna dokumentändring.

## Lokala prov i detta repo

Se [Kör lokalt](../README.md#kör-lokalt) och [CI-flödet](../.github/workflows/ci.yml) för rätt basrevision. Följ sedan den storiespecifika runbooken, som namnger de prover som faktiskt täcker AC. Om dokumentationen och den verifierade revisionen skiljer sig, rätta först runbooken; utgå inte från historiska testresultat.
