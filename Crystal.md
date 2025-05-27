<html>
<body>
<!--StartFragment--><h1 data-start="194" data-end="227">📘 Projekti Ülevaade – <em data-start="219" data-end="227">eEduka</em></h1>
<p data-start="229" data-end="452"><strong data-start="229" data-end="239">eEduka</strong> on haridusrakendus, mis võimaldab gümnaasiumiõpetajatel planeerida tunde, jagada õppematerjale ja jälgida õpilaste arengut. Projekti eesmärk on töötada välja MVP nelja kuu jooksul, kasutades <strong data-start="431" data-end="442">Crystal</strong>-meetodit.</p>
<hr data-start="454" data-end="457">
<h2 data-start="459" data-end="509">1. Kas Crystal-meetod sobib sellele projektile?</h2>
<p data-start="511" data-end="780">Crystal on kerge ja kohandatav agiilne meetod, mis sobib hästi väikeste kuni keskmise suurusega meeskondadele, kus rõhk on suhtlusel, koostööl ja kohanemisvõimel. Antud juhul on tegu 10-liikmelise kaugtiimiga, kus osalevad nii kogenud spetsialistid kui ka praktikandid.</p>
<p data-start="782" data-end="817">Crystal sobib siia konteksti, kuna:</p>
<ul data-start="818" data-end="1292">
<li data-start="818" data-end="880">
<p data-start="820" data-end="880">Meeskond ei ole väga suur (sobib Crystal Yellow või Orange).</p>
</li>
<li data-start="881" data-end="986">
<p data-start="883" data-end="986">Projekt on keskmise keerukusega MVP, mille puhul on vaja kiiret tagasisidet ja paindlikku planeerimist.</p>
</li>
<li data-start="987" data-end="1063">
<p data-start="989" data-end="1063">Kaugkoostöö tõttu peab olema palju tähelepanu teadlikul kommunikatsioonil.</p>
</li>
<li data-start="1064" data-end="1197">
<p data-start="1066" data-end="1197">Klient on küll vähem kättesaadav, kuid selgelt määratletud suhtlusviisid (nt iganädalane tagasiside) toetavad Crystal'i lähenemist.</p>
</li>
<li data-start="1198" data-end="1292">
<p data-start="1200" data-end="1292">Praktikantide kaasamine soosib pidevat õppimist, mis on samuti Crystal’i väärtustes oluline.</p>
</li>
</ul>
<hr data-start="1294" data-end="1297">
<h2 data-start="1299" data-end="1343">2. Valitud Crystal “värv”: Crystal Yellow</h2>
<p data-start="1345" data-end="1385">Valime <strong data-start="1352" data-end="1370">Crystal Yellow</strong> meetodi, kuna:</p>
<ul data-start="1386" data-end="1735">
<li data-start="1386" data-end="1482">
<p data-start="1388" data-end="1482">Meeskonna suurus (10 inimest) ületab Crystal Clear’i soovituslikku piirangut (kuni 6 inimest).</p>
</li>
<li data-start="1483" data-end="1611">
<p data-start="1485" data-end="1611">Projekt on mõõduka keerukusega – MVP sisaldab erinevaid funktsionaalsusi (tunniplaanid, failide jagamine, õpilaste jälgimine).</p>
</li>
<li data-start="1612" data-end="1735">
<p data-start="1614" data-end="1735">Crystal Yellow lubab suuremat fookust struktureeritud suhtlusel, testimisel ja rollijaotusel, säilitades samas agiilsuse.</p>
</li>
</ul>
<hr data-start="1737" data-end="1740">
<h2 data-start="1742" data-end="1778">3. Crystal-elementide kohandamine</h2>
<h3 data-start="1780" data-end="1811">💬 Osmootne kommunikatsioon</h3>
<p data-start="1813" data-end="2095">Kuna kogu töö toimub kaugtööna, asendame "osmootse kommunikatsiooni" igapäevaste <strong data-start="1894" data-end="1927">15-minutiliste stand-up’idega</strong> Zoomis. Kasutame Slacki kanalit jooksva info jaoks ning iga nädal koondame edusammud Notioni või GitHub Wiki lehele, et kõik saaksid vajaliku info kätte asünkroonselt.</p>
<hr data-start="2097" data-end="2100">
<h3 data-start="2102" data-end="2128">🛡️ Isiklik turvalisus</h3>
<p data-start="2130" data-end="2237">Loome <strong data-start="2136" data-end="2161">usaldusliku keskkonna</strong>, kus iga liige saab vabalt esitada ideid ja rääkida probleemidest. Selleks:</p>
<ul data-start="2238" data-end="2444">
<li data-start="2238" data-end="2309">
<p data-start="2240" data-end="2309">Kasutame retrospektiive iga iteratsiooni lõpus (ilma süüdistamiseta).</p>
</li>
<li data-start="2310" data-end="2344">
<p data-start="2312" data-end="2344">Rakendame "no blame" poliitikat.</p>
</li>
<li data-start="2345" data-end="2444">
<p data-start="2347" data-end="2444">Julgustame projektijuhti ja vanemarendajaid aktiivselt kuulama praktikante ja nooremaid liikmeid.</p>
</li>
</ul>
<hr data-start="2446" data-end="2449">
<h3 data-start="2451" data-end="2503">⏱️ Iteratiivne arendus ja ajaraamid (timeboxing)</h3>
<p data-start="2505" data-end="2657">Projekti jooksul toimub <strong data-start="2529" data-end="2561">8 kahe-nädalast iteratsiooni</strong>. Iga iteratsiooni alguses toimub planeerimine ja lõpus ülevaatus koos kliendiga. See võimaldab:</p>
<ul data-start="2658" data-end="2839">
<li data-start="2658" data-end="2755">
<p data-start="2660" data-end="2755">Iteratiivset funktsioonide lisamist (nt 1. iteratsioon: login, 2. iteratsioon: tunniplaan jne).</p>
</li>
<li data-start="2756" data-end="2801">
<p data-start="2758" data-end="2801">Varajast vigade tuvastamist ja parandamist.</p>
</li>
<li data-start="2802" data-end="2839">
<p data-start="2804" data-end="2839">Paindlikku muutuste integreerimist.</p>
</li>
</ul>
<hr data-start="2841" data-end="2844">
<h3 data-start="2846" data-end="2870">👥 Kliendi kaasamine</h3>
<p data-start="2872" data-end="3022">Kuna klient saab osaleda ainult kord nädalas, kasutame seda aega <strong data-start="2937" data-end="2982">keskseks demosessiooniks ja otsustamiseks</strong>. Samuti saadame igal nädalal e-kirjaga:</p>
<ul data-start="3023" data-end="3118">
<li data-start="3023" data-end="3059">
<p data-start="3025" data-end="3059">Demo video või link testkeskkonda.</p>
</li>
<li data-start="3060" data-end="3118">
<p data-start="3062" data-end="3118">Lühikese kokkuvõtte töödest ja küsimused/arutelupunktid.</p>
</li>
</ul>
<hr data-start="3120" data-end="3123">
<h3 data-start="3125" data-end="3157">📚 Pidev õppimine meeskonnas</h3>
<p data-start="3159" data-end="3197">Praktikandid kaasatakse juba varakult:</p>
<ul data-start="3198" data-end="3444">
<li data-start="3198" data-end="3251">
<p data-start="3200" data-end="3251">Neile määratakse mentor (1 disainer ja 1 arendaja).</p>
</li>
<li data-start="3252" data-end="3348">
<p data-start="3254" data-end="3348">Nad alustavad testimisest ja dokumentatsioonist ning liiguvad edasi väiksemate arendustöödeni.</p>
</li>
<li data-start="3349" data-end="3444">
<p data-start="3351" data-end="3444">Iga kahe nädala tagant toimub "õppehommik", kus tiim jagab teadmisi või tööriistade kasutust.</p>
</li>
</ul>
<hr data-start="3446" data-end="3449">
<h2 data-start="3451" data-end="3477"><html>
<body>
<!--StartFragment--><h2 data-start="3451" data-end="3477">4. Riskid ja maandamine</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Risk | Kirjeldus | Lahendus
-- | -- | --
Kommunikatsioonikatkestus | Slackis ja Zoomis suhtlus võib jääda ebajärjepidevaks | Korrapärased videokoosolekud + iganädalane raport
Ebamäärased rollid | Osad liikmed ei tea täpselt, mille eest vastutavad | Rollid määratletakse esimeses iteratsioonis ja dokumenteeritakse GitHub Wikisse
Praktikantide madal produktiivsus | Vähene kogemus võib aeglustada tööd | Mentorprogramm, järk-järguline ülesannete keerukus, pidev tagasiside

</div></div><!--EndFragment-->
</body>
</html>
</div></div><!--EndFragment-->
</body>
</html>