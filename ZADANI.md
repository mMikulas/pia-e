# Správa amatérských florbalových soutěží

Návrh zadání semestrální práce z KIV/PIA-E

## 1. O co jde

Sám hraju amatérsky florbal, proto jsem si vybral téma z tohoto prostředí. Menší ligy a turnaje se často organizují přes sdílené tabulky a skupinové chaty, výsledky se přepisují ručně a hráči pak těžko hledají, kdy a kde vlastně hrají.

Aplikace má organizátorovi umožnit založit soutěž, přijmout do ní týmy, naplánovat zápasy a zapisovat výsledky. Tabulka se z výsledků počítá sama. Rozpis, výsledky a tabulku uvidí kdokoliv bez přihlášení.

Soutěží se myslí liga i turnaj. Oboje se hraje na tabulku a pravidla jsou stejná, liší se hlavně tím, jak dlouho soutěž trvá.

## 2. Uživatelské role

- Návštěvník si prohlíží veřejnou část a může se zaregistrovat.
- Registrovaný uživatel si upravuje profil a může přihlásit tým do soutěže.
- Vedoucí týmu se stará o svůj tým a jeho soupisku. Roli získá, když mu administrátor schválí přihlášku týmu.
- Zapisovatel vyplňuje zápisy zápasů, ke kterým byl přidělen.
- Administrátor spravuje uživatele, soutěže, haly a rozpis a schvaluje přihlášky a zápisy.

Jeden uživatel může mít víc rolí. Hráči na soupisce účet v aplikaci mít nemusí.

## 3. Funkce

### Uživatelé

- registrace, přihlášení a odhlášení
- úprava profilu a změna hesla
- administrátor může uživatele vyhledat, zablokovat a změnit mu role

### Soutěže a týmy

Administrátor založí soutěž a vyplní název, typ (liga nebo turnaj), termín, uzávěrku přihlášek a maximální počet týmů. Uživatelé do ní pak hlásí týmy. Administrátor přihlášku schválí nebo zamítne a k zamítnutí napíše důvod.

Vedoucí přijatého týmu vyplní soupisku. U hráče se uvádí jméno, post a případně číslo dresu. Hráč může být v jedné soutěži jen v jednom týmu.

Ne každá soutěž potřebuje evidovat všechno, proto se při jejím založení nastaví:

- jestli se vede podrobný zápis, nebo stačí konečné skóre. Bez podrobného zápisu se nezobrazují statistiky hráčů a soupiska není povinná.
- jestli se používají čísla dresů. Pokud ano, musí mít každý hráč na soupisce číslo vyplněné.

### Rozpis a výsledky

Zápasy plánuje administrátor ručně. Vybere týmy, halu, začátek a zapisovatele. Aplikace nedovolí naplánovat zápas, pokud je hala, některý z týmů nebo zapisovatel ve stejnou dobu obsazený. Naplánovaný zápas může administrátor přeložit nebo zrušit.

Po zápase zapisovatel vyplní zápis. V jednodušší variantě zadá jen skóre. V podrobné zadává góly, vlastní góly, asistence a tresty i s časem a skóre se spočítá z gólů. Administrátor zápis schválí, nebo ho s poznámkou vrátí k opravě. Do tabulky a statistik se počítají jen schválené zápasy. O pořadí rozhodují body, potom rozdíl skóre a počet vstřelených gólů.

### Veřejná část

- titulní stránka s nejbližšími zápasy a posledními výsledky
- tabulka soutěže
- statistiky hráčů (góly, asistence, body, trestné minuty), pokud soutěž vede podrobný zápis
- detail zápasu, týmu a hráče
- vyhledávání zápasů podle soutěže, týmu, haly a data
- vyhledávání hráčů podle jména
- stránka s pravidly a návodem pro vedoucí týmů

Delší seznamy a výsledky hledání jsou stránkované.

## 4. Co aplikace neřeší

Platby, prodloužení a nájezdy, vzájemné zápasy při rovnosti bodů, přestupy během soutěže a napojení na systémy Českého florbalu.

## 5. Potenciální rozšíření

- vygenerování rozpisu každý s každým
- play-off po základní části
- živé skóre během zápasu přes WebSocket
- e-maily při změně zápasu a vyřízení přihlášky
- REST API s dokumentací v OpenAPI
- přihlášení přes OAuth2
