# 2D Sacīkšu Spēle
Autors: Alekss Artis Kopeika
Vienkārša 2D stila autosacīkšu spēle, kurā spēlētājam ir jābrauc ar automašīnu, izmantojot tastatūras taustiņus un iegūt punktiem.

Iedvesmas spēle: Road Fighter (1984)
[Saite uz informāciju par Road Fighter (1984)](https://en.wikipedia.org/wiki/Road_Fighter).

Šī ir ātra 2D stila autosacīkšu spēle, kurā spēlētājs ieņem sacīkšu autovadītāja lomu uz noslogotas šosejas. Galvenais uzdevums ir kontrolēt transportlīdzekli, izvairīties no šķēršļiem un krāt punktus, droši braucot uz priekšu. Paredzētajai auditorijai patīk retro stila arkādes un dinamiskas reakcijas spēles. No oriģinālās iedvesmas spēles tiks saglabāta *top-down* jeb skata no augšas koncepcija un ātruma palielināšanas mehānika, vienkāršojot grafiku līdz vienkāršām 2D līnijām un formām, scoreboard - lai spēlētājs redzētu savus rezultātus, ātrumu un degvielu.

## Mērķis, noteikumi un spēles cikls
Spēlētājs cenšas sasniegt pēc iespējas lielāku punktu skaitu un nobraukto distanci, neietriecoties malās vai citos šķēršļos. Progresu un punktus iegūst par katru veiksmīgi nobraukto sekundi un distanci. Spēle beidzas uzreiz pēc avārijas, un jaunu mēģinājumu var sākt, nospiežot attiecīgu taustiņu.

Spēlēšanas cikls sastāv no šādiem soļiem:
1. Spēlētājs palaiž spēli un nospiež taustiņu **W**, lai uzsāktu kustību.
2. Mašīna sāk braukt uz priekšu, un ekrānā sāk augt ātrums un punkti.
3. Spēlētājs izmanto taustiņus **A** un **D**, lai stūrētu starp joslām.
4. Spēlētājs kontrolē ātrumu ar taustiņiem **W** un **S**, reaģējot uz situāciju uz ceļa.
5. Pēc sadursmes spēle apstājas, parādot gala rezultātu, un tiek piedāvāts sākt no jauna.

## Vadība
| Darbība | Taustiņš | Rezultāts |
| :--- | :---: | :--- |
| Gāze | W | Palielina ātrumu.|
| Bremze | S | Samazina ātrumu.|
| Braukt pa labi | D | Pārvieto auto pa labi.|
| Braukt pa kreisi | A | Pārvieto auto pa kreisi.|
| Sākt/Restart | Spacebar | Sāk vai atsāk spēli.|

## Spēles objekti un mehānikas
* **Spēlētāja mašīna:** Pārvietojas pēc lietotāja komandām un reaģē uz taustiņu nospiešanu.
* **Ceļa joslas:** Vizuāls fons, kas rada kustības ilūziju un ierobežo braukšanas laukumu.
* **Ātruma rādītājs:** Informācijas panelis, kas atspoguļo aktuālo ātrumu un punktus.

Galvenās spēles mehānikas:
* Paātrinājuma un inerces kontrole.
* Joslu maiņas un stūrēšanas sistēma.
* Punktu uzskaites sistēma atkarībā no laika un distances.
* Sadursmju reģistrācija un spēles beigu nosacījums.

*Ja spēlētāja mašīnas koordinātas sakrīt ar šķēršļa robežām, iestājas sadursmes situācija, kuras sekas ir spēles apturēšana un punktu skaitīšanas pārtraukšana.*

## Spēles ekrāna makets
Zemāk ir redzams plānotais spēles izskats.

![image](f1sim.png)

## Īss tehniskais plāns C++
Spēli ir paredzēts izstrādāt, izmantojot **C++** programmu valodu.

Nepieciešamie mainīgie:
* `int playerSpeed` – glabā pašreizējo mašīnas ātrumu.
* `int score` – uzkrāj spēlētāja iegūtos punktus.
* `bool isGameOver` – nosaka, vai spēle ir beigusies.

Pseidokods spēles ciklam:
```text
WHILE spēles_statuss == ACTIVE:
    JA nospiests('W') tad playerSpeed = playerSpeed + 1
    JA nospiests('A') tad pozīcijaX = pozīcijaX - 5
    JA nospiests('D') tad pozīcijaX = pozīcijaX + 5
    score = score + 1
    ATJAUNINĀT ekrānu()












