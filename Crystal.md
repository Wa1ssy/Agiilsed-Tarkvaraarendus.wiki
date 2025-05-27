# Create the content for the GitHub wiki page in markdown format
md_content = """
# eEduka Projekt – Crystal Meetodi Rakendamine

## Projektinimi: *eEduka*

**Kirjeldus:** Tegemist on uue haridusrakendusega, mis aitab gümnaasiumide õpetajatel planeerida tunde, jagada õppematerjale ja jälgida õpilaste arengut. Rakendus peab töötama nii mobiilis kui veebis.

---

## 1. Kas Crystal-meetod sobib sellele projektile?

Crystal-metoodika sobib hästi *eEduka* projekti jaoks mitmel põhjusel. Esiteks on tegemist 10-liikmelise tiimiga, mis sobitub hästi Crystal Orange variandi alla, kuna see on mõeldud just 10–20 inimesega meeskondadele. Crystal rõhutab inimkeskset lähenemist, suhtlust ja paindlikkust, mis on eriti oluline olukorras, kus kogu töö toimub kaugtööna ning praktikantide osalemine eeldab juhendamist ja toetamist.

Kliendi piiratud saadavus (üks kord nädalas) tähendab, et on oluline efektiivne ja struktureeritud tagasiside kogumine. Crystal-meetodi iteratiivne ülesehitus ja kergekaaluline dokumentatsioon aitavad hoida kontakti kliendiga ja teha vajadusel muudatusi arendusprotsessis. Lisaks aitab pidev õppimine ja isiklik turvalisus hoida tiimi motiveerituna ning luua keskkond, kus ka praktikandid saavad areneda.

Kokkuvõttes toetab Crystal just selliseid väiksemaid kuni keskmise suurusega, muutustele avatud projekte, kus koostöö ja inimlik faktor on kriitilise tähtsusega.

---

## 2. Crystal “värv”: **Crystal Orange**

Crystal Orange on sobiv valik, kuna:
- Meeskonnas on 10 liiget.
- Projekt kestab 4 kuud ja hõlmab mitut rolli (arendajad, testija, disainerid, praktikandid).
- Kliendi kaasamine on piiratud.
- Vajalik on iteratiivne arendus ja paindlik reageerimine muutustele.

---

## 3. Kohandatud Crystal-elemendid

### Osmootne kommunikatsioon

Kuna kõik töötavad kaugtööl, tuleb loomulikku suhtlust asendada hästi korraldatud virtuaalse suhtlusega. Igapäevased 15-minutilised stand-up koosolekud videokõnes (Zoom/Teams), Slacki kanalid kiireks infovahetuseks ja nädalakokkuvõtted tagavad, et info liigub vabalt ning keegi ei jää kõrvale.

### Isiklik turvalisus

Luuakse keskkond, kus kõik saavad avatult jagada ideid ilma hirmuta. Kasutatakse regulaarselt retrospektiive, kus igaüks saab jagada oma kogemusi ja muresid. Vältitakse süüdlaste otsimist, keskendutakse probleemide lahendamisele ja õppimisele. Praktikantidele määratakse mentorid.

### Iteratiivne arendus ja ajaraamid (timeboxing)

Projekt jagatakse 4 iteratsiooniks, igaüks kestab 1 kuu. Igas iteratsioonis arendatakse konkreetne MVP osa: planeerimismoodul, õppematerjalide jagamine, õpilaste arengu jälgimine, mobiilitoe testimine. Iteratsiooni lõpus toimub tagasiside kogumine ja vajadusel järgmise iteratsiooni plaani kohandamine.

### Kliendi kaasamine

Kuna klient saab osaleda ainult kord nädalas, siis koostatakse ette põhjalik kokkuvõte tehtust ja küsimused. Kohtumise ajal keskendutakse tagasisidele ja prioriteetide korrigeerimisele. Lisaks hoitakse klienti kursis Slacki või e-posti kaudu vahekokkuvõtetega.

### Pidev õppimine meeskonnas

Praktikantidele antakse lihtsamad ülesanded, mille abil nad õpivad samm-sammult. Korraldatakse lühikesi sisekoolitusi ja paarisprogrammeerimist. Mentorid jälgivad praktikantide arengut ja annavad jooksvalt tagasisidet. Iga iteratsiooni järel tehakse õppimise kokkuvõte.

---

## 4. Riskid ja nende leevendamine

| Risk | Kirjeldus | Lahendus |
| ---- | --------- | -------- |
| Kommunikatsioonikatkestus | Kaugtiimis võib info kaduma minna. | Igapäevased stand-up'id, dokumenteerimine, ühine tööriistade kasutus. |
| Rollide segadus | Uutel liikmetel võib olla raske mõista oma ülesandeid. | Selged tööjaotused, juhendid, mentorisüsteem. |
| Praktikantide aeglane sisseelamine | Kogemuse puudumine takistab edenemist. | Lihtsad ülesanded, paaristöö, mentorid, järkjärguline vastutuse suurendamine. |

---

## 5. Ajakava ja iteratsioonide plaan

Projekti kestus on 4 kuud ja see jaotatakse 4 iteratsiooniks, igaüks kestab 4 nädalat. Iga iteratsiooni lõpus toimub testimine ja kliendi tagasiside kogumine. Iteratsioonide sisu:

- **Iteratsioon 1:** Planeerimismooduli prototüüp
- **Iteratsioon 2:** Õppematerjalide jagamine
- **Iteratsioon 3:** Õpilaste arengu jälgimine
- **Iteratsioon 4:** Mobiilitugi ja lõppviimistlus

Tagasiside kogutakse iganädalastel kliendikohtumistel ja iga iteratsiooni lõpus retrospektiivil.

---

## 6. Tööjaotus ja rollid

| Roll | Ülesanded projektis | Crystal’i põhimõtte tugi | Märkused |
| --- | --- | --- | --- |
| Praktikant | Testib ja kirjutab dokumentatsiooni | Pidev õppimine | Vajab mentorit |
| Arendaja | Funktsionaalsuse arendamine | Sage tarnimine | Töötavad paarides |
| Disainer | Kujundused ja UX | Osmootne kommunikatsioon | Töötab tihedalt arendajatega |
| Testija | Testib funktsionaalsust | Iteratiivne arendus | Tagab kvaliteedi iga iteratsiooni lõpus |
| Projektijuht | Koordineerib tööd, suhtleb kliendiga | Isiklik turvalisus | Viib läbi retrospektiive |

---

## 7. Crystal-põhimõtete realiseerumine

| Crystal omadus | Kuidas see ilmneb projektis? |
| --- | --- |
| Sage tarnimine | MVP iga 2 nädala tagant testijale ja kliendile |
| Isiklik turvalisus | Arutelud ilma hinnanguteta, retrospektiivid |
| Osmootne kommunikatsioon | Igapäevased 15-min koosolekud videos |
| Pidev õppimine | Praktikantide mentorlus, paaristöö |

---

## 8. Crystal-meetodi skeem

![Crystal Skeem](A_diagram_visually_representing_the_Crystal_Agile_.png)
"""

# Save the content to a Markdown (.md) file
file_path = "/mnt/data/eEduka_Crystal_Projekt.md"
with open(file_path, "w", encoding="utf-8") as f:
    f.write(md_content)

file_path
