Risikoer ved ett sky-basert helpdesk system.

Dette er en ros analyse hvor vi finner risikoer ved ett sky-basert helpdesk system.

I denne ROS analysen bruker vi 5-Punktskala for sannsynlighet og konsekvens på linje som SSB for å holde oss i tråd med dem.

I tilleg viser jeg fram gradene og forklaringen av dem i utgangspunktet at de som leser denne kanskje ikke har vært borti SSB sin ROS.

Sannsynelighet
-
Meget liten
Mindre enn 10 % sannsynlig og/eller inntreffer hvert 5. år eller sjeldnere
Verdi 1-2  i risikomatrisen

Liten
10-30 % sannsynlig og/eller inntreffer hvert år eller sjeldnere
Verdi 3-4 i risikomatrisen

Moderat
30-60 % sannsynlig og/eller inntreffer 2-4 ganger per år
Verdi 5-9 i risikomatrisen

Stor
60-90 % sannsynlig og/eller inntreffer månedlig
Verdi 10-15 i risikomatrisen

Svært stor
Over 90 % sannsynlig og/eller inntreffer ukentlig
Verdi 16-25 i risikomatrisen

Konsekvens
-
1. Ubetydelig
2. Lav
3. Moderat
4. Alvorlig
5. Svært Alvorlig

*Du finner utdypelsen av hva hvert steg av konsekvensne på attlasian
![alt text](image.png)


ROS - Risiko Analysen er under her.
---

| Risko  | Konsekvens| Tiltak for å unngå       | # |
|--------|-----------|--------------------------|--------|
|     Delt unødvendig sensitiv informasjontil annet team      |Unødvendig men lite konsekvens spørs hva som ble delt|unngå å dele sensitiv informasjon|1|        
|Zendesk systemene stanser, blir borte, midlertidlig nede|Brukere får ikke rappotert problemene, og får ikke løst dem, spørs om sakene hindrer jobb eller ikke altså kan brukeren jobbe eller ikke uten å få løst saken|Ute av våre hender hvis vi bruker ekstern sky service, kan prøve å ha midlertidlig sted å legge inn problemer/ta kontakt med IT direkte via TLF f.eks|2|
|Aktør får tak i en zendesk konto|Aktøren kan sende ut Rats, Progammer og annet til brukere ved å late som at de er IT-KS / Annet|Sikkerhetskontroll, 2fa, streng passord krav|3|
| | | | |

|#| Sannsynlighet | Konsekvens | Farge? |
|--|---|---|-----|
| 1 | 3 | 2 | Lys Gul|
| 2 | 1 | 2 | Grønn |
| 3 | 1 | 4/3 | Rødt/Gul |

Forklaring og begrunnelse av farge, sannsynlighet og konsekvens.
--

1. har sannsynlighet på 3 siden det har god sjanse at det skjer hvis en  Ansatt trenger biståelse og risiko på 2 siden det er bare en annen ansatte som ser det på zendesk systemene, og epostene til zendesk går gjennom HTTPS via nettside eller via eget? epost tjenste i outlook, derfor Lys Gul.

2. Har sannsylighet på 1 siden det er vanligvis driftet fra ekstern, og konsekvens på 2 siden hvis pureservice går ned stanser det ikke drift av våre servere, bare hovedsakelig kundeservice, det kan lett bli erstattet med å sende en melding til kundeservice eller gå opp fysisk, derfor Grønn.

3. Har sannsynlighet på 1 ettersom sjanse for at det skjer er liten siden en konto er sikret via 2FA, og minimum passord. konsekvensen er høy siden en aktør kan finne fram data, informasjon, diverse filer fra gamle saker i zendesk systemet, derfor Rødt/Gul.

Konklusjon
---

Man ser at 2 trenger man ikke forsåvidt å gjøre noe med, 1 må man ha i bakhodet, og 3 spørs på hva man tenker konsekvensen kan være på må strammes litt mere inn ettersom konsekvensen kan bli høy av hva slags informasjon en aktør kan finne frem.