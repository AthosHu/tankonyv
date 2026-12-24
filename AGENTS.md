# Az interaktív tankönyv szerkesztési szabályai

- Minden új vagy frissített lecke minden oldalán legyen jól olvasható, görgetés közben is elérhető **Tankönyv** gomb. Közvetlenül a projekt nyitólapjára vezessen akkor is, ha a tanuló a OneNote-ból érkezett. A gyökérben lévő leckék webes hivatkozása `./`, önálló fájlként megnyitva a cél a [Tankönyv](https://athoshu.github.io/tankonyv/). Mobilon is ellenőrizd a gomb működését.
- A leckék és a tartalomtár illusztrációi az adott kor és kultúra jellemző ábrázolásmódját kövessék. Több korszak esetén az egyes példákhoz külön válassz stílust. A mai rekonstrukciókat különböztesd meg az eredeti forrásoktól.
- Új anyag v1-gyel indul. Módosításkor a következő egész verziószám kerüljön a fájlnévbe, a felületre és az esetleges ZIP nevébe. A korábbi változatokat őrizd meg. A Tankönyv és a megosztott hivatkozások a verziószám nélküli, mindenkori legfrissebb kiadást megnyitó címre mutassanak. A tartalomtár frissítésekor az `index.html` hivatkozását is igazítsd az új kiadáshoz.
- Minden interaktív HTML-felületen szerepeljen diszkréten, a jobb alsó sarokban a következő vízjel pontosan ebben a formában.

  Created by FlagellumDeiAthosHu with the help of ChatGPT-6 Astra.

- A nyilvános memoriterjegyzékben csak a szerzők, címek, évfolyamok és választási útmutatók szerepeljenek. A szövegeket tartalmazó önálló, offline olvasót és forrását tartsd a nyilvános táron kívül.
- Őrizd meg a már megosztott hivatkozásokban szereplő témakör-azonosítókat. A mintacím helyét a kész leckének szánt, verziófüggetlen link vegye át.

## Két nyelv és navigáció

- A Tankönyv nyitólapján a négy illusztrált tantárgyi csempe jelenjen meg. A tantárgy kiválasztása után a felső fülekkel lehessen váltani. A tantárgyakhoz ne tegyél külön visszagombot. A közvetlen hivatkozások hagyják ki a kezdőlapot.

- Minden új vagy frissített anyag magyarul és angolul is használható legyen. A fejlécben egyetlen, kis zászlóikonnal és HU vagy EN felirattal ellátott gomb váltson nyelvet. A gomb a célnyelvet jelezze. Nyelvváltáskor maradjon meg az aktuális témakör, keresés, illetve feladatállapot. A felület, szöveg, ábrafeliratok és feladatok is legyenek kétnyelvűek. Az eredetiben tanulandó szövegeket őrizd meg. Az angol címek mellett a magyar műcím is legyen azonosítható.
- A nyelvet a `tar-lang` helyi beállítás őrizze meg, az explicit `?lang=en` vagy `?lang=hu` hivatkozás élvezzen elsőbbséget. A leckére és a tartalomtárra mutató link a kiválasztott nyelven nyíljon meg. Mindkét nyelven, telefonon és asztali böngészőben is próbáld ki.
- A tantárgyak sorrendje Történelem, Irodalom, Magyar nyelv, Képregények. A tartalomtár háttere legyen papírszerű. A kis képekhez ne kerüljön külön magyarázat vagy nyitókérdés. A nagy témakörök a helyükön nyíljanak le, felugró ablak nélkül. A római szám kerüljön a cím elé a kártyán, a lenyíló részben és a keresési találatokban is. A római szám színe mindig egyezzen meg a cím színével. A képre ne kerüljön szám.
- A témakörök római és a leckék arab számozása tantárgyanként minden évfolyam elején újraindul. Egy évfolyamon belül az arab sorszámok folytatódjanak a következő témakörben és szerzőcsoportban is. Az egyes leckék belső alcímei a lecke számához kapcsolódjanak, például a 10. lecke két része 10.1. és 10.2. Az évfolyam nélküli képregénycsoportoknak önálló címlistájuk van. A számozás a teljes adatsorból készüljön, szűrés és nyelvváltás közben is maradjon azonos. A kártyán szerepeljen a benne található leckék számtartománya.
- A fejezetcímek legyenek rövidek és egyértelműek diákok és tanárok számára is. A Használati útmutató (User guide) gombbal elérhető rövid, kétnyelvű leírást tartsd naprakészen, különösen az első megnyitható leckék hozzáadásakor.

- Az angol nézetben minden szerző, történelmi személy és egyéb személy neve az angolban használatos alakban szerepeljen. A magyar neveknél a keresztnév kerüljön a családnév elé, ékezetekkel. Az összetett családneveket kezeld együtt. Mindkét névalakra lehessen keresni mindkét nyelven. A forrásként közölt eredeti szöveg és az eredeti műcím maradjon hű a forráshoz.
- A Magyar nyelv Adattárában a kétnyelvű fogalmakat a megadott évfolyam és témakör szerint őrizd meg. A különböző témákban visszatérő címszavak maradjanak a megfelelő helyeken. A témakörök azonosítóit és az Adattár megosztott hivatkozásait frissítéskor tartsd meg.
- Magyar nézetben a Nyelvi adattárban és a keresési találatokban csak a magyar címszó és a magyar magyarázat jelenjen meg. Angol nézetben az angol címszó mellett a lenyitott magyarázatban a magyar megfelelő is szerepeljen. Mindkét nézetben mindkét nyelv címszavaira lehessen keresni.
- A Nyelvi atlasz választóoldalának címe `#nyelvi-atlasz`. A két térképet a választóoldalról és a keresőből új lapon, a `./Nyelvi_atlasz.html` állandó címen nyisd meg. Mindig add meg a kiválasztott nyelvet (`?lang=hu` vagy `?lang=en`) és a térkép azonosítóját (`#vilag` vagy `#nyelvjarasok`). A magyar nyelvjárások leírásait a tanár adja meg. Ezeket külön kérés nélkül ne egészítsd ki és ne írd át.
- Az Adattár alapértelmezett sorrendje a megadott tananyag sorrendje. Témakörönként először a bal, majd a jobb hasábot töltsd fel fentről lefelé. Ez a keresési találatokra és a választható betűrendre is érvényes. A magyarázatok kinyitásakor ne kerüljenek át címszavak a másik hasábba. Telefonon a két hasáb tartalma egymás alatt, folyamatos listaként jelenjen meg.

## Leckék és terjedelem

- A képregényelemzések kivételével a kész lecke a tartalomtárból új böngészőlapon nyíljon meg (`target="_blank" rel="noopener"`). A lefelé görgethető szöveg rövid, összefüggő magyarázatokat kapcsoljon áttekinthető vázlatpontokhoz. Kerüld a diavetítést. A háttér és az ábrázolás igazodjon a korszakhoz és a témához.
- Használj bőségesen képeket, ábrákat és interaktív feladatokat. Ha segíti a megértést, javasolj a konkrét leckéhez kipróbálható minijátékot vagy animációt.
- Frissítés előtt mérd fel a fájlméreteket és a közzétett webhely várható méretét. Jelezd előre, ha a kérés megközelíti az ingyenes szolgáltatás korlátait vagy jelentősen növelheti a forgalmat. Javasolj kisebb megoldást, például közösen használt, tömörített képeket vagy külön elérhető videót. Az aktuális értékeket a [GitHub Pages korlátai](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) és a [GitHub fájlméretei](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) alapján ellenőrizd.

## Történelmi atlasz

- A nem latin betűs helyneveknél a latin betűs átírás mellett a helyi írásmódot is add meg. A korabeli és a mai névalakot különítsd el.
- Az ókori városrajzokon a hangulatot idéző házakat és mellékutcákat jelöld szemléltetőnek. Az újabb korok városait az ábrázolt időponthoz tartozó térképek és ellenőrizhető helyadatok alapján rajzold meg. A hiányokat és a bizonytalanságokat jelezd.
- A városrajz visszalépés gombja a helyszínlista fölé kerüljön. A tanári vaktérképről a szemléltető részletek maradjanak le.

A Magyar rendszerváltozás leckéinek kidolgozásakor az Antall-kormány leckéjében a Boross-kormányt, a Medgyessy- és Gyurcsány-kormányok leckéjében a Bajnai-kormányt is tárgyald. A leckék számozása ettől nem változik.

## Olvasási beállítások és képregényelemzések

- A hosszabb magyar és angol folyószövegek alapértelmezésben sorkizártak, az utolsó soruk balra zárt. Címeket, rövid feliratokat, verssorokat, gombokat és felsorolásokat ne nyújts szét. Az Aa gombbal választható balra zárást tartsd meg, az olvasó beállítása mindig élvezzen elsőbbséget.
- A Tankönyvben és a hosszabb leckékben tartsd meg az Aa olvasási beállításokat. A gyengénlátó mód és a szellős szöveg gyorsbeállítás, a méret, az Atkinson Hyperlegible betűtípus, az erős kontraszt, a térköz és az igazítás külön is változtatható. A kiválasztott beállításokat a böngészőben a tankonyv-reading-1 kulccsal tárold. A szöveg és a háttér színét együtt add meg. Ellenőrizd a tördelést telefonon, 200%-os betűmérettel is.
- Az elemzések az olvasás után készülnek. A befejezést és az értelmezéseket ne rejtsd spoilerzár mögé. A Képregények fülön először a kiadók szerepeljenek, lenyitva címenként saját rajzos ikonnal. Az elemzések a kiadótól, a keresőből és a közös jegyzékekből is a Tankönyvön belül, ugyanazon a lapon nyíljanak meg. Visszalépéskor maradjon meg a lista és a keresés. Őrizd meg az önálló, állandó hivatkozásokat is. A képelemzéshez szükséges részleteket azonosítható forrással és alkotói adatokkal közöld. A jelöléseket mindig a ténylegesen megjelenő képhez igazítsd, és ellenőrizd őket nagyításban is.
- A képregényekhez közös fogalomtár, alkotói és szereplői névjegyzék tartozik. Az önállóan is érthető jellemzésekhez adj forrást és sorold fel az összes érintett feldolgozott művet. A kritikákat különítsd el az órai értelmezéstől, ahol lehet, hivatkozz rájuk az elemzésben is.
- A külön lapon megnyíló Képregényes atlasz városrajzai szemléltető illusztrációk. Jelezd a kitalált helyek és az eltérő történetváltozatok bizonytalanságait.
