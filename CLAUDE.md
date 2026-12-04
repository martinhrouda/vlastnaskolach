# Vlast na školách — web

Statický web neziskové iniciativy. Bez buildu, bez frameworku, bez závislostí.
Otevřeš `index.html` v prohlížeči a vidíš výsledek.

## Kontext projektu

Vzdělávací iniciativa, která vozí do základních škol bezplatné workshopy
o občanské angažovanosti, moderních dějinách a kritickém myšlení. Cílovka:
žáci 8. a 9. tříd, hlavně v odlehlejších regionech. Financováno z Evropského
sboru solidarity (projekt č. 2026-1-CZ01-ESC30-SOL-000404388, přes DZS,
06/2026–05/2027). Pětičlenný tým, všichni to dělají vedle školy a práce.

Hlavní účel webu: aby se škola mohla přihlásit o workshop.

## Struktura

```
index.html    jednostránkovka (hero, témata, odezva, Instagram, tým, podpora, přihláška)
gdpr.html     zásady ochrany osobních údajů
hub.html      /hub: přidání interního hubu (Google Sites) na plochu telefonu,
              jinak přesměruje na Sites; ikony v assets/app/, hub.webmanifest;
              iPhone dostane hub.mobileconfig (webový klip přes celou obrazovku)
style.css     celý design systém, proměnné nahoře
assets/       logo, ikona, loga EU a ESC
podpisy/      obrázky pro e-mailové podpisy, servírované na /podpisy/
```

## Design systém

Barvy a písma jsou v `:root` v `style.css`. Vychází z brand manuálu
(červenec 2026) a **neměň je bez vyžádání**:

```
--indigo  #190881   primární, nadpisy, tmavé sekce
--red     #d80300   akcent, tlačítka, linky nad kartami
--green   #16532e   --yellow #f4b200   --orange #ff8e09   doplňkové
```

Písmo: **Inter** na nadpisy i text, hostované v `assets/fonts/` (variable
font, subsety latin + latin-ext), ne přes Google Fonts. Proměnná `--display`
je jen alias na `--text` — nechaná kvůli tomu, že ji používá celé CSS.

**Joost** (Type-O-Tones) z brand manuálu je jen v logu, a to jako obrázek.
Jako webfont ho na web nedávat. Co o něm víme (září 2026):

- Type-O-Tones **žádnou bezplatnou licenci nemá**, ani nekomerční. Soubory
  z blogfonts.com jsou nelicencovaná stará verze 2.005, které navíc chybí
  č ď ě ň ř ť ů. Aktuální placená verze 3.5 má Latin-2, tedy češtinu.
- Pro logo, tiskoviny a karetní hru stačí **Desktop licence**: dovoluje
  tisk i použití na webu jako obrázek. **Webfont licence** výrobu fyzických
  produktů výslovně zakazuje, pro hru se nehodí.
- Licence je na počet počítačů — stačí ten, na kterém vzniká grafika.

Vizuální jazyk stojí na ostrých hranách, velké typografii a hodně bílého
prostoru. Žádné stíny, žádné gradienty, žádné zaoblené rohy kromě kruhů.

**Dekorativní geometrické tvary nepoužívat.** V heru byl pruh z červeného
čtverce, modrého a zeleného kruhu a žlutého obdélníku — v brandingu Vlasti
se takhle tvary nepoužívají, odstraněno 22. 9. 2026. Kruhy zůstávají jen
tam, kde mají funkci (profilové fotky týmu).

Fotky z výjezdů jsou v `assets/vyjezdy/` (karusel v sekci Odezva) a řídí se
pravidly v části „Fotky žáků" níž. Popisek mají jen fotky, kde něco
říká (kdo, co se dělo); u pracovních listů a podobných detailů ne,
popisek ke každé fotce působí roboticky.

## Co se nesmí rozbít

**EU viditelnost v patičce je grantová povinnost.** Logo „Spolufinancováno
Evropskou unií" i celý disclaimer o názorech autorů musí zůstat na každé
stránce. Totéž číslo projektu.

**`[hidden] { display: none !important; }`** v `style.css` musí zůstat.
Formulář má `display: grid`, což by jinak přebilo skrývání a po odeslání
by pod poděkováním zůstal viset prázdný formulář.

**Logo.** Používej `assets/logo.png` (barevné) a `logo-white.png` (na indigo).
Zdrojová loga jsou v `~/Documents/vlast/LOGA/novy branding/`, ale jsou to
čtverce 2000×2000 s velkým prázdným okolím — před použitím ořezat na bbox.
Staré modré logo připomínající ikonu Wi-Fi je zavržené, nepoužívat.

## Mobilní menu

Pod 620 px se odkazy z hlavičky schovají do vysouvacího panelu za tlačítkem
`.menu-toggle`. Skrývání závisí na třídě `js` na `<html>` (nastavuje ji inline
skript v `<head>`) — bez JS zůstanou odkazy vidět, zalomené pod logem.
Nad 620 px se pět odkazů vejde (ověřeno až do 621 px); při přidání šestého
odkazu breakpoint přeměřit. Hlavička je sticky, proto `scroll-padding-top`
na `html` — při změně výšky hlavičky ho upravit.

## Profil hubu pro iPhone

`hub.mobileconfig` je **podepsaný** binární soubor, přímo ho neupravovat.
Zdroj (nepodepsaný plist), certifikát a postup podpisu jsou mimo repo
v `~/Documents/vlast/hub/podpis/README.txt`. Klip vede na `/hub?z=plocha`,
takže změna cíle hubu profil nevyžaduje.

Podpis je certifikátem Let's Encrypt pro www a **platí do 21. 12. 2026**.
Potom profil funguje dál, jen nové instalace ukážou „Neověřeno". Nový
certifikát jde vydat jen přes záznam TXT `_acme-challenge.www` — výjimka
z pravidla o DNS, jen se souhlasem a po vydání záznam smazat. Ověření
souborem nejde, Vercel si `/.well-known/acme-challenge/` bere pro sebe.

## Posuvný pás

Mezi fakty a sekcí „O projektu" je `.pas` — vodorovný pruh s texty, který se
při rolování posouvá doleva. Hýbe s ním skript na konci `index.html`: počítá,
jak daleko je pruh při průchodu oknem, a podle toho nastaví `translate3d`.
Posouvá se nejvýš o 38 % šířky stopy, takže zprava nikdy nedojde text —
při změně počtu slov to ověř, stopa musí zůstat výrazně širší než okno.
Respektuje `prefers-reduced-motion`; bez JS pruh jen stojí.

## Karusely

Témata, citace ze škol, fotky z výjezdů a Instagram jsou vodorovné stopy
`.karusel-stopa` se scroll-snapem. Posouvají se prstem, kolečkem i klávesnicí
i bez JS; skript na konci `index.html` jen přidá šipky `.karusel-sipky`
a vypne je na krajích. Na telefonu (pod 620 px) jsou šipky schované.
Karty v karuselech se záměrně neanimují (viz komentář ve skriptu animací).

Sekce „Jak to probíhá" (průběh workshopu) byla 4. 12. 2026 odstraněna;
praktické údaje (učebna, projektor, 20–60 žáků) jsou v úvodu témat.

## Instagram

Žádný widget ani embed od Instagramu. Obálky osmi příspěvků jsou stažené
v `assets/instagram/<kód příspěvku>.jpg` a vedou na příspěvek — web tak
nic nenačítá z Instagramu a nepotřebuje cookie lištu. Výměna příspěvků
je ruční: stáhnout obálku z profilu, uložit pod kódem z URL, upravit
odkazy v sekci `#instagram`. Na web nedávat příspěvky, kde jsou vidět
žáci, ani příspěvky o Akademii Díky, že můžem.

## Podpořte nás

Sekce `#podporte` (žlutý pruh) a odkaz v menu i patičce. Tlačítko `#donio`
zatím nikam nevede (`aria-disabled`). Až poběží sbírka na Donio (cíl
50 000 Kč), doplnit `href`, smazat `aria-disabled` a text změnit na
„Podpořit na Donio".

## Typografie textů

Tohle na webu hlídej, jsou to chyby, které učitel pozná na první pohled:

- **Pevná mezera po jednopísmenných slovech** — `k s v z o u a i` (i velká)
  nesmí zůstat na konci řádku. Píše se `v&nbsp;patnácti`, `8.&nbsp;a&nbsp;9.`
- **Pevná mezera** i po `č.` před číslem a mezi číslem a jednotkou (`3&nbsp;h`).
- **České uvozovky** jsou `„takto“`, ne `"takto"`.
- **Pomlčka** `–` s mezerami, ne spojovník `-`. Rozsahy bez mezer: `8.–9.`
- **Řádek nikdy nesmí skončit číslovkou.** Číslo se váže pevnou mezerou
  ke slovu za ním: `8.&nbsp;a&nbsp;9.&nbsp;třídy`, ne `8. a 9.` na konci řádku.
- **Nadpis nesmí ztratit smysl zalomením.** Proto je v heru celá věta
  „Už v patnácti." svázaná pevnými mezerami.

## Formulář

Přihláška jede přes **Web3Forms** — žádný backend. `access_key` je přímo
v HTML (je to tak zamýšlené, není to tajemství).

**Kam chodí přihlášky.** Od 12. 10. 2026 na skupinu `prihlasky@vlastnaskolach.cz`
(členové Martin a Lena), dřív na `martin@`. Klíč se kvůli tomu neměnil —
adresa je přepnutá v účtu Web3Forms, ne v kódu. Kdo má přihlášky dostávat,
se proto řeší členstvím ve skupině, ne úpravou webu.

Aby skupina přijala poštu od Web3Forms (`notify@web3forms.com` je adresa
zvenčí domény), musí mít **„Kdo může přidávat příspěvky" = Kdokoli na webu**.
Bez toho se zprávy tiše odrazí odesílateli a v týmu se o tom nikdo nedozví.
Nový člen navíc musí mít odběr nastavený na **Každý e-mail**, jinak mu
přihlášky nechodí, i když je ve skupině.

**`info@vlastnaskolach.cz` je alias téhle skupiny** (přidán 12. 10. 2026).
Do té doby adresa **vůbec neexistovala** a pošta na ni se odrážela s chybou
550 5.1.1, přestože ji web uvádí na pěti místech — v patičce, u přihlášky,
v chybové hlášce formuláře a dvakrát v `gdpr.html` jako kontakt na správce
údajů. Alias proto nerušit. Při podobné změně kontaktu vždy ověřit skutečným
e-mailem, ne jen pohledem do konzole.

Odesílá se přes `fetch` v inline skriptu na konci `index.html`. Po úspěchu
se formulář skryje a odkryje se `#prihlaska-done`. Při chybě zůstane
vyplněný, tlačítko se odemkne a ukáže se `#form-error`.

Posílá se i `souhlas_gdpr`, aby byl v e-mailu doklad o uděleném souhlasu.

Resend ani jiná e-mailová služba není potřeba a nezaváděj ji — vyžadovala by
serverless funkci. Bude relevantní až u e-shopu, na automatické potvrzení
objednávky z vlastní domény.

## Nasazení

GitHub `martinhrouda/vlastnaskolach` → Vercel (projekt `vlastnaskolach`,
preset Other, root `./`). **Push na `main` = automatický deploy**, nic víc.

Doména `vlastnaskolach.cz` běží u Webglobe, DNS míří na Vercel:
`A @ → 216.198.79.1`, `CNAME www → 3752dbed6a0c44b2.vercel-dns-017.com`.
Apex přesměrovává na www.

**Do DNS nesahat kromě těch dvou záznamů.** `MX smtp.google.com` drží firemní
Gmail, nameservery drží doménu. Změna kteréhokoli z nich shodí týmu poštu.

## Návyk, který se tady vyplatil

Po každé změně **ověř skutečný stav na živém webu**, ne návratový kód zápisu
ani `git status`. Tenhle projekt už dvakrát tiše nasadil starou verzi —
jednou kvůli duplicitnímu repu, jednou kvůli necommitnutým změnám. Rychlá
kontrola v konzoli prohlížeče:

```js
document.querySelector('input[name=access_key]').value
/fetch\(form\.action/.test(document.documentElement.innerHTML)
```

## Jak psát texty

Česky, stručně, střední rejstřík — ani úřední, ani hovorové. Bez marketingových
frází a klišé. Cílem není znít dospěle a seriózně, ale srozumitelně pro učitele
a ředitele, kteří web čtou mezi hodinami.

## Co je v plánu

Řazeno podle toho, co nejvíc pomůže přihláškám škol.

**Reference a fotky z workshopů.** Sekce „Odezva ze škol" v `index.html`
stojí na pilotu na ZŠ Žulová: citace z článku školy a tři citace
z anonymního dotazníku od 9 žáků. Sbírat další — jedna škola je málo.

**Dohledatelnost.** Chybí `sitemap.xml`, `robots.txt` a strukturovaná data
(JSON-LD, typ EducationalOrganization). Učitel hledající „workshop občanská
výchova ZŠ zdarma" web nenajde.

**Skutečné měření.** Zatím se počítaly jen bajty a počty spojení, ne reálné
časy. Pustit PageSpeed Insights na živé URL a ve Vercel Analytics sledovat
jedno číslo: kolik návštěvníků odešle přihlášku. Nízká priorita.

**Fáze 2: prodejní sekce pro karetní vzdělávací hru** (jediný produkt).
Bez platební brány — objednávkový formulář, pak faktura a QR platba převodem.
Stripe ani Comgate nezavádět, dokud objem objednávek neporoste.
Pozor: Vercel má u tarifu Hobby zakázané komerční použití, e-shop si vyžádá
placený tarif nebo přesun jinam.

## Fotky žáků

**Souhlasy se zveřejněním podobizny nemáme a mít nebudeme.** Z toho plyne
tvrdé pravidlo: na web nesmí fotka, na které by šel kdokoli poznat.

Nestačí, že není vidět obličej. Rozhoduje, jestli člověka pozná někdo,
kdo ho zná — spolužák nebo rodič pozná mikinu, vlasy a místo v lavici.
U fotky z konkrétní třídy, konkrétní školy a konkrétního dne to platí
i pro záběry zezadu. Ty proto taky ne.

Projde jen detail bez člověka: ruce, pracovní list, materiály na stole,
prázdná učebna. Použité fotky žáků nemají vůbec: `workshop/pracovni-list.jpg`
je ořez ruky s pracovním listem, v `vyjezdy/` jsou pracovní listy, kartičky
na koberci a katedra. Do karuselu jen věci, které s workshopem souvisejí
(výzdoba školy ke 17. listopadu byla odstraněna). Týmová fotka v sekci O projektu
(`tym/tym-nachod.jpg`: Marek, Lena, Duy a Martin v Náchodě) žáky nemá,
souhlas všech čtyř potvrzen 4. 12. 2026. Fotka se výškou roztahuje podle textu vedle
(`object-fit: cover`), aby v sekci nevznikalo prázdné místo. `vyjezdy/nachod-lena-media.jpg` je Lena
s kartičkami na koberci; ořez je záměrně pod úrovní pasu žáků (z originálu
by šli poznat podle mikin), zůstaly jen nohy a boty. `vyjezdy/frydek-pracovni-listy.jpg`
je výřez z fotky celé řady žáků (originál ukazuje obličej, vlasy i svetry), zůstaly
jen ruce, propiska, pracovní listy a džíny. `vyjezdy/lektori-media.jpg` je jen Martin a Marek do pasu; originál
ukazuje kolem nich hlouček žáků s obličeji, ořez končí těsně před nimi. Pozor i na pracovní listy: bingo z Náchoda má ve
políčkách napsaná křestní jména žáků, proto na webu není.

Až budou souhlasy, dá se to uvolnit. Nejjednodušší cesta: přidat do
domluvy se školou dotaz, jestli má od zákonných zástupců souhlas
s fotografováním pro propagaci, a odpověď si zaznamenat.

## Vztah k Akademii Díky, že můžem

Celý tým jsou absolventi Akademie Díky, že můžem. **Se spolkem ani
s Akademií ale nejsme nijak spojení** — žádné partnerství, žádná
zastřešující organizace. Na webu proto nesmí být nic, co by spojení
naznačovalo: ani loga, ani samolepky a slidy s brandingem DŽM na fotkách.

Pozor na článek ZŠ Žulová, který jako lektory uvádí „mladé lektory
z Akademie Díky, že můžem". Je to omyl školy. Proto z něj na webu
citujeme jen větu o reakci žáků a na článek neodkazujeme.
Stálo by za to poprosit školu o opravu.

Být absolventem Akademie je osobní fakt jednotlivce — v medailonku
u člena týmu se uvést dá, jako organizační vazba ne.
