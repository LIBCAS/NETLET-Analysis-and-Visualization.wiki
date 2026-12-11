# Uživatelská dokumentace aplikace NETLET Analysis & Visualization

Aplikace slouží k prohlížení a porovnávání katalogů historické korespondence. Umožňuje vyhledávat dopisy, sledovat jejich časové a geografické rozložení a zkoumat vztahy mezi osobami, profesemi a tématy. Tento návod popisuje všechny stránky dostupné v aplikaci a základní práci s jejich ovládacími prvky.

## Jak začít

1. Na úvodní stránce vyberte jeden nebo více katalogů. Vedle názvu katalogu můžete otevřít jeho detail tlačítkem s ikonou informací.
2. Podle potřeby vyplňte další podmínky: období **Od** a **Do**, osobu, místo, klíčové slovo nebo jazyk. U polí s nabídkou vyberte odpovídající položku.
3. Tlačítkem s ikonou lupy otevřete výsledky na časové ose. Tlačítko **View** na kartě otevře zvolený typ vizualizace s nastaveným výběrem.

Karty bez aktivního tlačítka **View** zatím neotevírají samostatnou stránku.

### Navigační lišta

Navigační lišta v horní části aplikace slouží k přechodu mezi stránkami a ke změně jazyka:

- Kliknutím na logo **NETLET** se vrátíte na úvodní stránku.
- Nabídka **Typy zobrazení** se zobrazuje na stránkách vizualizací. Vyberte v ní požadovaný pohled; aktuálně otevřený pohled je označen. Při přechodu se zachová výběr katalogů a filtrů.
- Odkaz **Projekt NETLET** je na úvodní stránce a otevře web projektu v nové kartě. **Nápověda** otevře tento manuál v nové kartě.
- Tlačítky **CS / EN** přepnete jazyk rozhraní mezi češtinou a angličtinou. Aktivní jazyk je zvýrazněn.

Na užším displeji otevřete položky navigace tlačítkem s ikonou nabídky. Stejným tlačítkem nebo klávesou **Esc** nabídku zavřete.

### Společné ovládání vizualizací

V levém panelu se vybírají katalogy a zpřesňují výsledky pomocí facetů. Hranici mezi panelem a obsahem lze na stránkách s děleným rozložením přetáhnout.

#### Používání facetů

Facety jsou skupiny filtrů v levém sloupci obrazovek zobrazení, například **Autoři**, **Adresáti**, **Místa odeslání**, **Klíčová slova** nebo **Jazyky**. Skupinu rozbalíte kliknutím na její záhlaví. Dostupné skupiny se mohou podle zvoleného pohledu lišit.

1. V části **Katalogy** zaškrtněte katalogy, které chcete zahrnout. Volba **Vybrat všechny** změní výběr všech katalogů najednou.
2. Rozbalte požadovanou skupinu facetů. Do vyhledávacího pole můžete zadat část názvu; seznam hodnot se tím zúží. Vyhledávání funguje i bez diakritiky.
3. Kliknutím na hodnotu ji zahrnete do filtru. Chcete-li naopak dopisy s danou hodnotou vyloučit, použijte ikonu zákazu vedle ní. Číslo u hodnoty udává počet odpovídajících záznamů.
4. Aktivní podmínky najdete v části **Vybrané filtry**. Jednotlivou podmínku odstraníte kliknutím na její řádek s ikonou koše. Výsledky a vizualizace se po změně výběru aktualizují.

U autorů a adresátů lze ikonou osoby filtrovat zvolenou osobu bez ohledu na to, zda je autorem, nebo adresátem. Některé skupiny mají vnořené podskupiny; kliknutím na název podskupiny vyberete celou její hodnotu, zatímco položky uvnitř lze vybírat jednotlivě.

Nad většinou vizualizací je graf s počty dopisů podle roku. Kliknutím na rok vyberete jeden rok, tažením přes graf vymezíte delší období. Výběr můžete zrušit ovládacím prvkem grafu. Změna období upraví související výsledky.

Výběr katalogů a filtrů se promítá do adresy stránky. Odkaz na aktuální zobrazení proto můžete zkopírovat z adresního řádku prohlížeče.

## Přehled stránek

### Úvodní stránka (`/` a `/home`)

<img width="900" alt="home" src="https://github.com/user-attachments/assets/bfda8faa-e264-4f27-a994-fda9e3b055f2" />

Úvodní stránka obsahuje vyhledávací formulář a karty dostupných vizualizací. Slouží k vytvoření výchozího výběru katalogů, dat, osob, míst, klíčových slov a jazyků. Po odeslání vyhledávání se otevře **Časová osa**. Volbou karty přejdete přímo na vybranou vizualizaci.

### Časová osa (`/timeline`)

<img width="900" alt="timeline" src="https://github.com/user-attachments/assets/c2c266cf-2345-4a75-b5cb-1de4d69db780" />


Strán
<img width="1742" height="1384" alt="timeline" src="https://github.com/user-attachments/assets/c2c266cf-2345-4a75-b5cb-1de4d69db780" />
ka zobrazuje počty dopisů v čase a pod grafem tabulku jednotlivých dopisů. Přepínačem **křivka / sloupce** změníte podobu grafu; volba **dva grafy** zobrazí oddělené grafy. Časový výřez lze upravit přímo v grafu.

#### Tabulka výsledků

Nad tabulkou se zobrazuje vybrané období a celkový počet nalezených dopisů. Řádky odpovídají zvoleným katalogům, aktivním facetům a časovému výřezu v grafu. Každý řádek obsahuje identifikátor dopisu, katalog, autora, adresáta, místo odeslání, místo určení a datum. Pokud datum není k dispozici, zobrazí se v jeho sloupci výstražná ikona.

Kliknutím na název katalogu, jméno nebo místo otevřete příslušný detail. Ikona informací na konci řádku otevře detail dopisu; ikona šipky otevře jeho záznam v HIKO. Stránkováním nad tabulkou přejdete na další výsledky a můžete zvolit zobrazení 10, 25 nebo 100 dopisů na stránku.

### Mapa (`/map`)

<img width="900" alt="map" src="https://github.com/user-attachments/assets/fae81315-dc68-40be-9c19-92a7fa6bf60f" />

Mapa ukazuje místa spojená s korespondencí a spojnice mezi místy odeslání a určení. Velikost značek odpovídá počtu záznamů podle legendy na stránce. Volbou **Zobrazit spojnice** lze spojnice skrýt nebo znovu ukázat. Kliknutí na místo nebo spojnici otevře panel s odpovídajícími dopisy; z něj lze přejít na detail dopisu. Výběr v levém panelu a časový graf omezují zobrazená data. Mapu lze přibližovat a posouvat.


<img width="1061" height="646" alt="image" src="https://github.com/user-attachments/assets/6760214b-ecd5-47d7-b499-e66a8c2ab8b5" />

Volba **Zobrazení státních hranic podle roku** zapíná panel s dostupnými roky v pravém horním rohu mapy. Kliknutím na rok zobrazíte státní hranice pro zvolený rok jako vrstvu nad mapou; vybraný rok je zvýrazněn. Opětovným kliknutím na stejný rok vrstvu skryjete. Zrušením zaškrtnutí volby skryjete celý panel i zobrazené hranice. Nabídka roků se přizpůsobuje časovému výběru v grafu.


### Vztahy mezi osobami (`/identities`)
<img width="900" alt="identities" src="https://github.com/user-attachments/assets/f8e02209-55cb-44eb-92c2-168461021b08" />

Síťový graf ukazuje vazby mezi autory, adresáty a zmíněnými osobami. Výběr katalogů, filtrů a období mění rozsah sítě. Kliknutí na uzel osoby otevře související přehled korespondence; na detail jednotlivého dopisu lze přejít z informačního panelu. Najetí na položku v levém panelu pomáhá příslušnou osobu v grafu zvýraznit.

### Centralita (`/centrality`)
<img width="900" alt="centrality" src="https://github.com/user-attachments/assets/2195b171-dad2-4d89-8db0-8f02a0b456d2" />

Síťový graf slouží ke zkoumání postavení osob v korespondenční síti. Filtry a časový graf umožňují omezit zkoumané dopisy. Volba **Včetně hlavních aktérů** mění zahrnutí hlavních osob daných katalogů. Volba **Zobrazit všechna jména** upravuje zobrazení popisků v grafu. Kliknutím na uzel otevřete údaje o příslušné osobě a jejích dopisech.

### Vztah mezi dvěma sítěmi (`/relation`)
<img width="900" alt="relation" src="https://github.com/user-attachments/assets/49954077-bb2b-4fcf-b2b6-066c438cb00b" />

Stránka porovnává korespondenční sítě dvou katalogů. V levém panelu **Katalogy pro porovnání** vyberte další katalog; nedostupné kombinace jsou neaktivní. Časové rozmezí a další filtry mění zobrazené vztahy. Volby **Včetně hlavních aktérů** a **Zobrazit všechna jména** upravují síťový graf. Kliknutí na uzel zobrazí související dopisy v informačním panelu.

### Profese (`/professions`)
<img width="900" alt="professions" src="https://github.com/user-attachments/assets/197a483e-ac44-4ba7-b989-d551e737eb3b" />

Stránka porovnává profesní skupiny osob v korespondenci. Dva kruhové grafy ukazují rozdělení profesí podle počtu dopisů a podle počtu osob; síťový graf zobrazuje vztahy mezi profesními skupinami. V části **Zobrazit identity** určíte, zda se mají započítat autoři, adresáti, nebo obě skupiny. Výběr katalogů, filtrů a období aktualizuje grafy.

### Klíčová slova (`/keywords`)
<img width="900" alt="keywords" src="https://github.com/user-attachments/assets/9c23c8b8-47d2-4fa0-8cc9-5c3ce80bebcd" />

Stránka zobrazuje témata korespondence. Kruhový graf ukazuje rozdělení klíčových slov a další grafy jejich vazby na autory a adresáty. V části **Zobrazit identity** lze obě skupiny zapnout nebo vypnout. Filtry v levém panelu a výběr období mění zobrazené výsledky.

### Období (`/periods`)
<img width="900" alt="periods" src="https://github.com/user-attachments/assets/679cb760-d49c-4356-b99d-8a6f0c6a548e" />

Stránka porovnává klíčová slova a profese ve třech obdobích. Pro každé období se v grafech zobrazuje samostatné rozdělení. V levém panelu lze navíc zaškrtnout konkrétní klíčová slova a tím srovnání zúžit. K dispozici jsou také běžné filtry a časový výběr.

### Dynamika korespondenčních souborů (`/catalogs`)

Stránka porovnává vývoj počtu dopisů v jednotlivých katalozích podle roku. Každý katalog má v čárovém grafu vlastní křivku a jeho název je uveden v legendě. Po najetí na graf se zobrazí přesné počty dopisů pro daný rok. Posuvníkem pod grafem můžete zúžit nebo posunout zobrazený časový úsek.

Facety v levém panelu umožňují omezit porovnání například podle autora, adresáta, místa, profese, klíčového slova nebo jazyka. Po změně filtru se křivky přepočítají. Výběr katalogů se na této stránce v levém panelu nezobrazuje, protože graf slouží k jejich vzájemnému porovnání.

### Detail katalogu (`/catalog/:id`)
<img width="900" alt="catalog_tgm" src="https://github.com/user-attachments/assets/d8d57e5c-a7df-42d4-a853-5998505574ed" />

Detail uvádí počet dopisů a počty autorů, adresátů a zmíněných osob v katalogu. Graf ukazuje rozložení korespondence v čase. V části **Korespondence** lze vybrat hlavní osobu a sledovat její časový přehled. Ikona lupy u počtu dopisů otevře časovou osu omezenou na daný katalog.

### Detail dopisu (`/letter/:id`)
<img width="900" alt="letter_tgm_492" src="https://github.com/user-attachments/assets/eefc3d32-2ffb-41f4-aa07-790ecde2a627" />

Detail dopisu sdružuje datum, autory, adresáty, zmíněné osoby, místa odeslání a určení a mapu. Následují údaje o obsahu, například klíčová slova, jazyky, incipit, explicit, abstrakt a dostupný text. Sekce **Repozitáře a verze** uvádí údaje o dochovaných kopiích a jejich uložení, pokud jsou v záznamu vyplněny. Kliknutím na jméno nebo místo otevřete příslušný detail.

### Detail osoby/instituce (`/identity/:id`)
<img width="900" alt="identity_global_49538" src="https://github.com/user-attachments/assets/f2ec9bbb-114c-4412-84bf-cc0f4a3a67cd" />

Stránka uvádí základní údaje o osobě, její profese a počty dopisů podle role autora, adresáta nebo zmíněné osoby. Grafy ukazují vývoj v čase, zastoupení katalogů a nejčastější korespondenční partnery. Výběrem partnera v grafu lze zobrazit časový průběh vzájemné korespondence.

### Detail místa (`/place/:id`)
<img width="900" alt="place_global_74" src="https://github.com/user-attachments/assets/fc00250f-5e80-4dcd-907a-918feefe2d87" />

Stránka ukazuje název místa, jeho souřadnice, mapu a počty dopisů spojených s místem. Počty jsou rozděleny na dopisy odeslané z místa, doručené do místa a dopisy, v nichž je místo zmíněno. Pokud má záznam identifikátor GeoNames, je k dispozici odkaz na tuto službu.

## Když se nic nezobrazuje

Zkontrolujte, zda je vybrán alespoň jeden katalog a zda nejsou aktivní příliš úzké filtry nebo časové rozmezí. Použité filtry lze odebrat v levém panelu. Některé kombinace katalogů nebo období nemají dostupná data; aplikace v takovém případě zobrazí upozornění.
