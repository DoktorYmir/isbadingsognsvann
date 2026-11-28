# Vanntemperatur og is på Sognsvann

En fysisk basert døgnmodell for overflatetemperaturen i Sognsvann og for islegging, isvekst og isgang, drevet av
værdata fra Blindern. Modellen er implementert i notebooken `Sognsvann-temp-modell-v8.ipynb`.

Modellen er bevisst enkel: én tilstandsvariabel for vannet, og et lite sett for isen (tykkelse, snø, sørpe). Målet er
at hvert ledd skal ha en klar fysisk tolkning, og at de fleste konstantene enten er naturkonstanter eller har en
størrelse man kan vurdere mot litteratur og målinger. De frie parametrene kalibreres mot observerte isdatoer og
vanntemperaturer.

---

## Innhold

1. [Oversikt](#1-oversikt)
2. [Drivdata](#2-drivdata)
3. [Strålingsbalansen](#3-strålingsbalansen)
4. [Åpent vann](#4-åpent-vann)
5. [Islegging](#5-islegging)
6. [Isvekst – Stefans lov](#6-isvekst--stefans-lov)
7. [Overflatens energibalanse og smelting](#7-overflatens-energibalanse-og-smelting)
8. [Snø, overvann og gjenfrysing](#8-snø-overvann-og-gjenfrysing)
9. [Isgang](#9-isgang)
10. [Evaluering og kalibrering](#10-evaluering-og-kalibrering)
11. [Parametere og konstanter](#11-parametere-og-konstanter)
12. [Forenklinger og kjente begrensninger](#12-forenklinger-og-kjente-begrensninger)
13. [Kjøring](#13-kjøring)
14. [Referanser](#14-referanser)

---

## 1. Oversikt

Sognsvann (ca. 183 moh, areal ca. 0,57 km², middeldybde ca. 7 m, maks ca. 15 m) gjennomgår hvert år samme syklus:

1. **Sommer og høst:** et varmt blandingslag i overflaten utveksler varme med lufta og får solinnstråling.
2. **Høstavkjøling:** når vannet passerer 4 °C (maksimal tetthet), snur tetthetsgradienten. Kaldere vann blir lettere og
   legger seg øverst, og vind blander opp varmere vann nedenfra.
3. **Islegging:** en stille, kald natt når overflaten er nær 0 °C.
4. **Isvinter:** isen vokser nedenfra ved at varme ledes opp gjennom is og snø og ut i lufta. Snø isolerer, men kan
   også presse isen ned og gi sørpe som fryser til snø-is.
5. **Vår:** snøen smelter først, deretter isen, drevet av sol og varm luft. Isen blir porøs («råtten») og forsvinner.
6. **Etter isgang** varmes vannet opp igjen.

Modellen regner med tidssteg på ett døgn. Alle ledd er formulert som energiflukser (W/m²) eller kan tolkes slik.

```
           Blindern: T, nedbør, skydekke, vind
                         │
          temperaturkorreksjon (dT / høydegradient)
                         │
     ┌───────────────────┴────────────────────┐
     │ sol (astronomisk × skyer), langbølge   │
     └───────────────────┬────────────────────┘
          åpent vann     │         is
   ┌─────────────────────┴──────────────────────────┐
   │ T_w → mot T_eff        Stefan-vekst, snø,        │
   │ (blandingslag)         overvann, sørpe,          │
   │        │               smelting fra T_sa         │
   │   islegging ───────────────►     │               │
   │        ◄────────────────────── isgang            │
   └─────────────────────────────────────────────────┘
```

---

## 2. Drivdata

Døgnverdier fra Oslo–Blindern (SN18700) via seklima.met.no:

| variabel | symbol | bruk |
|---|---|---|
| middeltemperatur | $T_a$ (°C) | alt |
| nedbør | $P$ (mm) | snø og regn på isen |
| skydekke | $n$ (oktas, 0–8) | sol og langbølget stråling |
| middelvind | $U$ (m/s) | varmeovergang, blanding, islegging |
| høyeste middelvind | $U_{max}$ (m/s) | isgang (valgfri; ellers brukes $U$) |

**Representativitet.** Blindern ligger ca. 90 m lavere enn Sognsvann og i et byområde. Sognsvann ligger ved
skogkanten i en dal med kaldluftsdrenering fra Nordmarka. Modellen bruker derfor

$$T_a = T_{Blindern} + dT,$$

der $dT$ enten kalibreres eller settes fast. Med standard lapse rate (−0,65 °C/100 m) gir høydeforskjellen alene
$dT \approx -0{,}6$ °C. Som alternativ kan en høyereliggende stasjon (f.eks. Tryvannshøgda) brukes til en daglig
gradient, som også fanger inversjoner:

$$T_a = T_{Blindern} + \frac{T_2 - T_{Blindern}}{z_2 - z_{Blindern}}\,(z_{Sognsvann} - z_{Blindern}).$$

Vinden på Blindern måles i åpent terreng. Sognsvann er skjermet, så vindleddene i modellen tolkes som *relative*
mål på vind, og nivåforskjellen fanges av kalibrerte koeffisienter og terskler.

Datahull: korte hull i temperatur (≤ 5 døgn) interpoleres. Vind og skydekke fylles med månedsmiddel og nedbør med 0.
Etter hull på over 30 døgn startes simuleringen på nytt.

---

## 3. Strålingsbalansen

### 3.1 Kortbølget (sol)

Døgnmiddel av ekstraterrestrisk stråling $Q_0$ beregnes for 59,97° N fra solkonstanten, solbanen og dagslengden
(FAO-56). Klarværsstråling ved bakken er $Q_{klar} = 0{,}75\,Q_0$. Skyene tas hensyn til med Kasten & Czeplak:

$$S = Q_{klar}\left[1 - 0{,}75\left(\tfrac{n}{8}\right)^{3{,}4}\right].$$

Klarværsstrålingen er ca. 360 W/m² ved sommersolverv og ca. 10 W/m² ved vintersolverv. Fordi strålingen beregnes
for hver dag, øker den jevnt gjennom våren, uten sprangene man får av månedstabeller.

### 3.2 Langbølget (termisk)

Is og snø stråler som tilnærmet svarte legemer, mens atmosfæren stråler tilbake med en emissivitet $\varepsilon_a < 1$.
Netto langbølget stråling mot en overflate på 0 °C:

$$L_{netto} = \sigma\left(\varepsilon_a T_{a,K}^4 - T_0^4\right), \qquad T_0 = 273{,}15\ \mathrm{K}.$$

Klarværsemissiviteten følger Brutsaert, med damptrykket $e_a$ beregnet fra lufttemperaturen og en antatt relativ
fuktighet på 80 %:

$$\varepsilon_{klar} = 1{,}24\left(\frac{e_a}{T_{a,K}}\right)^{1/7}.$$

Skyer øker emissiviteten mot en overskyet verdi:

$$\varepsilon_a = \varepsilon_{klar}\,(1 - c^2) + 0{,}952\,c^2, \qquad c = n/8.$$

Typiske verdier for en vinter i Oslo er −70 W/m² i klarvær, −15 W/m² i overskyet vær og rundt −40 W/m² i snitt.
Dette leddet er avgjørende for snø og is. På klare dager med lufttemperatur litt over null stråler overflaten ut
mer varme enn lufta tilfører, og den smelter ikke. Uten dette leddet smelter modellen snø og is altfor fort.

---

## 4. Åpent vann

### 4.1 Blandingslaget

Overflatevannet beskrives som et godt blandet lag med dybde $D$ (`mix_depth`) og temperatur $T_w$. Energibalansen
er linearisert som en Newton-avkjøling mot en *effektiv* lufttemperatur:

$$\rho c_p D\,\frac{dT_w}{dt} = \alpha_s\,(T_{eff} - T_w),$$

$$T_{eff} = T_a + \frac{(1 - a_w)\, f_{sol}\, S}{\alpha_s} - \frac{k_{evap}\,\max(0,\,T_w - T_a)}{\alpha_s}.$$

- $\alpha_s$ (W/m²/K) samler fluksene av følbar varme, latent varme og langbølget stråling i ett lineært
  varmeovergangstall.
- Ledd 2 i $T_{eff}$ er solens bidrag. $a_w = 0{,}05$ er vannets albedo, og $f_{sol}$ (`solar_frac`) er andelen av
  strålingen som varmer selve blandingslaget. Resten passerer ned i dypere vann.
- Ledd 3 er ekstra fordampningsavkjøling når vannet er varmere enn lufta.

Tidskonstanten er

$$\tau = \frac{\rho c_p D}{\alpha_s} \approx 6{,}4\ \text{døgn for } D = 2\ \mathrm{m},\ \alpha_s = 15\ \mathrm{W/m^2/K},$$

og løses med Euler-steg på ett døgn: $T_w \leftarrow T_w + r\,(T_{eff} - T_w)$, der $r \le 1$ sikrer stabilitet.

### 4.2 To regimer rundt tetthetsmaksimum (4 °C)

| regime | fysikk | rate $r$ |
|---|---|---|
| $T_w > 4$ °C | normal sjiktning; vind øker varmeovergangen | $\min\!\left(1,\ \dfrac{1 + 0{,}1U}{\tau}\right)$ |
| $T_w \le 4$ °C | omvendt sjiktning; vind blander opp varmere vann nedenfra og *bremser* avkjølingen | $\min\!\left(1,\ \dfrac{1}{\tau\,(1 + k_v U)}\right)$ |

$k_v$ er `vind_mix_koeff`. Under 4 °C er dette hovedmekanismen for at vind forsinker islegging: så lenge det
blåser, må hele vannsøylen avkjøles før overflaten kan fryse.

Under isen holdes overflatevannet på 0 °C.

---

## 5. Islegging

Is legger seg når tre betingelser er oppfylt samtidig:

1. Overflatevannet er nær frysepunktet: $T_w \le 0{,}2$ °C.
2. Det er stille nok til at et tynt islag ikke brytes opp: $U <$ `vind_is_terskel`.
3. Lufta er kald nok: $T_a <$ `is_terskel`.

Isen starter da med tykkelse $h_0 = 2$ cm. Vindterskelen er en døgnmiddelverdi. Det er en grov proxy for om det
finnes en stille periode i løpet av natta.

---

## 6. Isvekst – Stefans lov

### 6.1 Varmeledning gjennom motstander i serie

Is vokser på undersiden, der vannet holder 0 °C. Den latente varmen som frigjøres ($\rho_i L$ per volum is) må ledes
opp gjennom isen, gjennom eventuell snø og ut fra overflaten til lufta. Disse tre leddene virker som motstander i serie:

$$\rho_i L\,\frac{dh}{dt} = \frac{T_f - T_{sa}}{\dfrac{h}{k_i} + \dfrac{d_s}{k_s} + \dfrac{1}{h_a}}.$$

Ganger man med $k_i$, blir hver motstand en *ekvivalent istykkelse*:

$$\frac{dh}{dt} = \frac{k_i}{\rho_i L}\cdot\frac{\max(0,\,-T_{sa})}{h + h_{snø} + h_{overflate}},$$

| ledd | i modellen | typisk størrelse |
|---|---|---|
| isen selv | $h$ | 0–60 cm |
| snø | $h_{snø} = r_s \cdot$ snø (mm v.e.) | $r_s$ (`sno_r`) ≈ 2–4 cm per mm for løs snø; pakket og vindblåst snø gir lavere verdi (søkeområde 0–3) |
| overflaten | $h_{overflate} = k_i / h_a$ | 7–15 cm ved $h_a$ = 15–30 W/m²/K |

Per døgn blir dette

$$\Delta h = k_{vekst}\,\frac{\max(0,\,-T_{sa})}{h + r_s\,\text{snø} + 100\,k_i/h_a}\quad[\mathrm{cm}],$$

med

$$k_{vekst} = \frac{k_i \cdot 86400}{\rho_i L}\cdot 10^4 = \frac{2{,}2 \cdot 86400}{917 \cdot 334000}\cdot 10^4 \approx 6{,}2\ \mathrm{cm^2/(°C \cdot døgn)}.$$

$k_{vekst}$ er altså en **fysisk konstant** og kalibreres ikke.

### 6.2 Forholdet til α i Stefans lov

Uten snø og overflatemotstand gir integrasjonen den klassiske Stefans lov:

$$h = \alpha\sqrt{\mathrm{FDD}}, \qquad \alpha = \sqrt{2\,k_{vekst}} \approx 3{,}5\ \mathrm{cm/(°C\cdot døgn)^{1/2}},$$

der FDD er summen av frostgraddøgn. Dette er den teoretiske øvre grensen. I praksis er α for innsjøer lavere, og den
varierer gjennom sesongen:

- **Snø** legger til en stor motstand. Fersk snø leder varme ca. ti ganger dårligere enn is, så noen centimeter snø
  tilsvarer flere desimeter is.
- **Overflatemotstanden** dominerer når isen er tynn, og avhenger av vinden gjennom
  $h_a = h_{a0} + h_{a,vind}\,U$. Vind øker varmetapet fra overflaten og dermed isveksten, mest i starten.

Modellen bruker derfor ikke én fast α. Den effektive α følger av motstandene til enhver tid.

### 6.3 Drivtemperaturen

Veksten drives av sol-luft-temperaturen $T_{sa}$ (avsnitt 7), ikke bare av lufttemperaturen. Klare, kalde netter
gir dermed raskere vekst på grunn av langbølget utstråling. Sterk sol gir tilsvarende langsommere vekst.

---

## 7. Overflatens energibalanse og smelting

### 7.1 Sol-luft-temperatur

Energitilførselen til en is- eller snøoverflate ved 0 °C er summen av turbulent varme fra lufta, absorbert sol og
netto langbølget stråling:

$$Q = h_a\,(T_a - 0) + (1 - a)\,\eta\,S + L_{netto} \equiv h_a\,T_{sa},$$

$$T_{sa} = T_a + \frac{(1 - a)\,\eta\,S + L_{netto}}{h_a}.$$

- $a$ er albedo: 0,80 for snø (når det ligger mer enn 0,5 mm v.e.) og 0,40 for is.
- $\eta$ (`sol_eff`) er andelen av absorbert sol som går til overflatens energibalanse.
- $h_a$ (`ha0` + `ha_vind`·U) er varmeovergangstallet for følbar og latent varme.

Fortegnet på $T_{sa}$ avgjør hva som skjer:

| | |
|---|---|
| $T_{sa} < 0$ | overflaten avgir varme: isen vokser (avsnitt 6), sørpe fryser |
| $T_{sa} > 0$ | overflaten mottar varme: $Q = h_a T_{sa}$ (W/m²) går til smelting |

### 7.2 Fra energi til smelting

Smeltevarmen er $L = 334$ kJ/kg. En energifluks på 1 W/m² gjennom et døgn smelter

$$\frac{86400}{334000} = 0{,}259\ \text{mm vann (snø, v.e.)}, \qquad \frac{86400}{917 \cdot 334000}\cdot 100 = 0{,}0282\ \text{cm is}.$$

Energien går **først til snøen**. Hvis snøen smelter helt i løpet av døgnet, går resten til isen, beregnet med isens
albedo. Snø beskytter dermed isen både ved å reflektere sola og ved å bruke opp smelteenergien.

Samme $h_a$ styrer både vekst og smelting. Med $h_a \approx 20$ W/m²/K tilsvarer det ca. 0,55 cm is eller 5 mm snø
per graddøgn, i tillegg til bidraget fra sol og langbølget stråling.

---

## 8. Snø, overvann og gjenfrysing

### 8.1 Snø på isen

Nedbør faller som snø når $T_a <$ 1 °C (`sno_temp_terskel`), ellers som regn. Snø regnes bare når det ligger is.
Snø som faller på åpent vann smelter.

### 8.2 Overvann og snø-is

Is flyter med et fribord som bestemmes av tetthetsforskjellen mellom vann og is. Isen kan bære snø med masse

$$m_{maks} = (\rho_w - \rho_i)\,h \approx 0{,}83\ \text{mm v.e. per cm is}.$$

Når snøen er tyngre enn dette, presses isen under vannflaten og vann trenger opp i snøen. Den vannmettede snøen
(sørpe) fryser til snø-is (hvit is) når overflaten er under null ($T_{sa} < 0$). Med antatt snøtetthet 300 kg/m³
gir 1 mm snø (v.e.) ca. 1/3 cm snø-is, der porene fylles av innsjøvann. Snø-is er en stor del av isdekket på norske
innsjøer, og den gjør isen tykkere enn Stefan-veksten alene tilsier.

### 8.3 Sørpe og gjenfrysing

Smeltevann fra snøen og regn som faller på isen forsvinner ikke. Det blir liggende som sørpe på isen og fryser til
is («overis») når overflaten igjen avgir varme:

$$\text{gjenfrosset} = \min\!\left(\text{sørpe},\ h_a\,\max(0,\,-T_{sa})\cdot 0{,}259\right)\ \text{mm}, \qquad \Delta h = \text{gjenfrosset}\cdot 0{,}109\ \text{cm/mm}.$$

Når selve isen smelter, regnes vannet som drenert bort gjennom sprekker og råker langs land.

---

## 9. Isgang

Vårisen smelter ikke jevnt. Kortbølget stråling trenger inn i isen og smelter langs korngrensene, slik at isen blir
porøs, stenglet og mister styrken. Modellen beskriver dette med to regler:

1. **Råtten is.** Isen regnes som råtten når den har smeltet ned til under `RAATE_ANDEL` (50 %) av sin største
   tykkelse den vinteren.
2. **Oppbrudd av tynn råtten is.** På en dag med smelting forsvinner råtten is helt hvis

$$h \le \min\!\left(h_{isgang} + k_{isgang}\,U_{max},\ H_{brudd,maks}\right).$$

$H_{brudd,maks}$ = 5 cm er et fysisk tak. Vind kan ikke bryte opp tykkere is på et lite, skjermet vann, så den må
smelte bort. Ellers forsvinner isen når $h$ når null.

Kravet om råtten is hindrer at tynn, nylagt is forsvinner på en mild dag tidlig i vinteren. Slik is må smelte helt.

---

## 10. Evaluering og kalibrering

### 10.1 Isdatoer fra modellen

For hver sesong (1. juli – 30. juni):

- **Islegging** er første dag i den første sammenhengende isperioden på minst `MIN_IS_DAGER` (5) døgn.
- **Isgang** er første isfrie dag etter den siste slike perioden.
- **Hull** er antall isfrie dager mellom modellens islegging og isgang.

`MIN_IS_DAGER` er en del av *definisjonen* av islegging og bør samsvare med hvordan fasiten er observert. Den
kalibreres derfor ikke, og notebooken viser hvor følsomt resultatet er for valget.

### 10.2 Kalibreringsmål

Per sesong:

$$J_s = \tfrac{1}{2}\left(|e_{legging}| + |e_{isgang}|\right) + w_{hull}\cdot\text{hull},$$

der $e$ er feil i døgn (straff 45 døgn hvis modellen ikke danner is) og $w_{hull} = 0{,}5$. Totalt mål:

$$J = \overline{J_s} + w_{vann}\cdot\mathrm{RMSE}(T_w),$$

med $w_{vann}$ = 5 døgn per °C, når vanntemperaturobservasjoner finnes.

### 10.3 Søk og kryssvalidering

Simuleringen er vektorisert, slik at tusenvis av parametersett kjøres samtidig. Kalibreringen er et tilfeldig søk
(20 000 sett, uniformt innenfor søkeområdene). Alle eksperimenter bruker de samme tilfeldige settene, slik at
forskjeller skyldes modellvalg og ikke flaks.

Prediksjonsevnen vurderes med **leave-one-season-out**. For hver vinter velges beste parametersett ut fra de andre
vintrene, og feilen måles på vinteren som ble holdt ute. Med ca. 8 vintre og 12 frie parametere er overtilpasning
en reell fare, så det er de kryssvaliderte tallene som teller.

Notebooken viser også **identifiserbarhet**: spredningen av hver parameter blant de 5 % beste settene. En parameter
som spenner over nesten hele søkeområdet, kan ikke bestemmes av dataene. Den bør heller settes fast til en fysisk
fornuftig verdi.

---

## 11. Parametere og konstanter

### 11.1 Kalibrerte parametere

| parameter | symbol | enhet | søkeområde | fysisk tolkning |
|---|---|---|---|---|
| `dT` | $dT$ | °C | −2,5 – 1 | temperaturforskjell Sognsvann − Blindern |
| `mix_depth` | $D$ | m | 1,5 – 4 | effektiv dybde av blandingslaget |
| `solar_frac` | $f_{sol}$ | – | 0,04 – 0,20 | andel sol som varmer blandingslaget |
| `vind_mix_koeff` | $k_v$ | (m/s)⁻¹ | 0,05 – 1 | vindens bremsing av avkjøling under 4 °C |
| `vind_is_terskel` | – | m/s | 1,5 – 6 | maks døgnvind for islegging |
| `is_terskel` | – | °C | −4 – 0 | maks lufttemperatur for islegging |
| `ha0` | $h_{a0}$ | W/m²/K | 4 – 30 | turbulent varmeovergang i stille vær |
| `ha_vind` | $h_{a,vind}$ | W/m²/K per m/s | 0 – 5 | økning i varmeovergang med vind |
| `sno_r` | $r_s$ | cm is per mm snø | 0 – 3 | snøens termiske motstand |
| `sol_eff` | $\eta$ | – | 0,2 – 1 | andel absorbert sol i overflatens energibalanse |
| `h_isgang` | $h_{isgang}$ | cm | 0 – 5 | tykkelse der råtten is går i stille vær |
| `isgang_vind` | $k_{isgang}$ | cm per m/s | 0 – 1 | vindens bidrag til oppbrudd |

### 11.2 Faste parametere og konstanter

| navn | verdi | begrunnelse |
|---|---|---|
| `alpha_s` | 15 W/m²/K | samlet varmeovergang for åpent vann |
| `evap_koeff` | 0,3 | ekstra fordampningsavkjøling (lite ledd) |
| `sno_temp_terskel` | 1 °C | grense mellom snø og regn |
| `h0` | 2 cm | istykkelse ved islegging |
| `k_vekst` | 6,2 cm²/(°C·d) | $k_i \cdot 86400 / (\rho_i L)$ |
| $k_i$ | 2,2 W/m/K | varmeledningsevne for is |
| $\rho_i$, $\rho_w$ | 917, 1000 kg/m³ | tetthet for is og vann |
| $L$ | 334 kJ/kg | smeltevarme |
| $\rho c_p$ | 998 · 4182 J/m³/K | varmekapasitet for vann |
| albedo | 0,05 / 0,40 / 0,80 | vann / is / snø |
| $\sigma$ | 5,67·10⁻⁸ W/m²/K⁴ | Stefan–Boltzmanns konstant |
| relativ fuktighet | 80 % | antatt i langbølgeleddet |
| `RAATE_ANDEL` | 0,5 | når isen regnes som råtten |
| `H_BRUDD_MAKS` | 5 cm | tykkeste is som kan brytes opp |
| snøtetthet ved overvann | 300 kg/m³ | 1 mm v.e. → 1/3 cm snø-is |

---

## 12. Forenklinger og kjente begrensninger

**Tidsoppløsning**

- Ett døgn per tidssteg. Døgnmiddelet skjuler at isen ofte legger seg i en stille natt, og at det kan smelte om
  dagen og fryse om natta. En døgnmiddeltemperatur rett over null gir derfor smelting i modellen, men i
  virkeligheten kan det like gjerne bli netto frysing.

**Vannet**

- Bare ett blandingslag. Sjiktningen om sommeren, høstomrøringen og varmelageret i dypvannet er ikke modellert
  eksplisitt, men fanges grovt av `mix_depth` og vindleddet under 4 °C.
- Ingen varmefluks fra vannet til isens underside. Om våren kan sol som trenger gjennom isen varme vannet under og
  gi smelting nedenfra. Det er ikke med.

**Is og snø**

- Ingen sublimering av snø (typisk 0,1–0,4 mm v.e. per døgn, avhengig av fuktighet og vind) og ingen snøfokk.
  Sublimering kan legges til hvis relativ luftfuktighet lastes ned. Da blir også langbølgeleddet mer presist.
- Snøens tetthet og varmeledningsevne er ikke tidsavhengige. All snø behandles likt i `sno_r`.
- Overvann og frysing av sørpe skjer momentant. Energien som brukes til å fryse sørpe, trekkes ikke fra
  Stefan-veksten samme døgn.
- Råtning av isen er beskrevet med en enkel terskel, ikke en egen fysisk modell for gjennomtrengende stråling.

**Drivdata**

- Blindern er ikke Sognsvann. Både temperatur, vind og snømengde kan avvike, og en konstant $dT$ fanger bare det
  systematiske avviket i temperatur.

**Kalibrering**

- Fasiten er bare isdatoer. Istykkelse og snødybde er ikke observert, så parametere som bare påvirker tykkelsen kan
  være dårlig bestemt. Målinger av istykkelse ville låst `ha0`, `sno_r` og overvann-leddet mye bedre.

---

## 13. Kjøring

1. Last ned døgndata for Blindern fra seklima.met.no: middeltemperatur, nedbør, skydekke, middelvind og helst
   høyeste middelvind. Dataene bør dekke alle vintrene i fasiten og starte sommeren før den første. Legg filene i
   samme mappe som notebooken med navn som matcher `Blindern*.csv`.
2. Valgfritt: legg data fra en høyereliggende stasjon som `Tryvann*.csv`.
3. Fyll inn islegging og isgang i `FASIT_TEKST` og eventuelle vanntemperaturer i `WATER_OBS`.
4. Kjør alle celler på nytt fra toppen (*Restart Kernel and Run All*). Hvert eksperiment tar typisk 5–10 sekunder.

Viktige innstillinger i seksjon 0:

| innstilling | betydning |
|---|---|
| `MIN_IS_DAGER` | definisjon av islegging (døgn) |
| `VEKT_HULL`, `VEKT_VANN` | vekter i kalibreringsmålet |
| `OVERVANN`, `LANGBOLGE`, `GJENFRYSING` | slår fysiske prosesser av og på |
| `RAATE_ANDEL`, `H_BRUDD_MAKS` | regler for isgang |
| `N_SOK`, `BIT` | antall parametersett og minnebruk |

---

## 14. Referanser

- Allen, R. G., Pereira, L. S., Raes, D. & Smith, M. (1998). *Crop evapotranspiration — Guidelines for computing crop
  water requirements.* FAO Irrigation and Drainage Paper 56. (Ekstraterrestrisk stråling.)
- Ashton, G. D. (red.) (1986). *River and Lake Ice Engineering.* Water Resources Publications. (Isvekst, varmeovergang.)
- Brutsaert, W. (1975). On a derivable formula for long-wave radiation from clear skies. *Water Resources Research*,
  11(5), 742–744.
- Kasten, F. & Czeplak, G. (1980). Solar and terrestrial radiation dependent on the amount and type of cloud.
  *Solar Energy*, 24, 177–189.
- Konzelmann, T. mfl. (1994). Parameterization of global and longwave incoming radiation for the Greenland Ice Sheet.
  *Global and Planetary Change*, 9, 143–164.
- Leppäranta, M. (2015). *Freezing of Lakes and the Evolution of their Ice Cover.* Springer. (Stefans lov, snø-is,
  isens energibalanse.)
- Stefan, J. (1891). Über die Theorie der Eisbildung, insbesondere über die Eisbildung im Polarmeere.
  *Annalen der Physik*, 278(2), 269–286.
