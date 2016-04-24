Test Github wiki markdown

[=#chapter_obsah]
[[PageOutline]]

= C++ =
Zde najdete základy syntaxe jazyka C++ \\
Pro základy programování mikroprocesorů doporučuji tento [[http://technika.tasemnice.eu/trac/raw-attachment/wiki/robotika_zaklady/Robotika_zaklady.pdf|manuál]] (pdf, zatím ve stádiu vývoje - připomínky vítány).\\
Použitelné vývojové prostředí (windows): [[http://sourceforge.net/projects/codeblocks/files/Binaries/13.12/Windows/codeblocks-13.12mingw-setup.exe|Code::Blocks]]\\
Dotazy je mozno posilat mi na adresu kuba.streit`<at>`gmail.com (misto `<at>` patri samozrejme zavinac - @).
{{{#!comment
** [wiki:homeworks Domácí úkoly] **
}}}

{{{
#!comment
== Orientace v následujícím textu ==
}}}

[=#chapter_zacatek_programu]
== Začátek programu ==
První věc, kterou uděláte, je připojení externích knihoven pomocí `#include`
  * standartní knihovny se píší do "ostrých" závorek `<>`
  * vlastní knihovny se píší do uvozovek `"`

Váš vlastní program pak začíná vždy funkcí `main`
{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  #include <avr/io.h>    //standartní knihovna
  #include "moje_knihovna.h"

  int main()
  {
      //muj kod
  }
  }}}
}}}

[=#chapter_komentare]
=== Komentáře ===
Občas je dobré připsat si ke kódu poznámky, abychom časem věděli, proč jsme co napsali. V C++ jsou dva způsoby jak psát komentáře:
 * `//` Tyto dvě lomítka uvozují komentář, trvající do konce řádku. Jakýkoli text od těchto dvou lomítek do konce řádku je komentář a na překlad a běh programu nemá vůbec žádný vliv
 * `/* ... */` Tento styl komentáře je použitelný pro rozsáhlejší poznámky, neboť uvozovací sekvence `/*` může ležet klidně třeba 200 řádků před ukončovacím `*/`
Kromě poznámek mají komentáře ještě jednu důležitou funkci. Při ladění programu se často stává, že potřebujeme aby se určitý již napsaný kus kódu prostě neprovedl. Jedna možnost, jak toho dosáhnout je tento kus kódu prostě ze zdrojového souboru vyjmout (případně si ho uložit do jiného souboru, abychom o něj nepřišli). To je ale nešikovné. Lepší je daný kus kódu takzvaně zakomentovat. Prostě ho označíme jako komentář a kompilátor ho při překladu bude ignorovat.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_promena]
== Proměná ==
Proměná je kus paměti počítače, který si můžeme v programu vyhradit pro naše data. Proměné se dělí podle toho, jaká data v nich chceme ukládat. Podle typu proměné se při jejím vytvoření zabere správně velký kus paměti. Bohužel v C++ není velikost proměných daná pouze jejich typem, ale závisí také na překladači. Proto se může stát, že stejná proměná bude jinak velká na PC a na mikroprocesoru (uP). Velikosti proměných v následující tabulce jsou vzaté experimentálně pro PC z MS Visual Studio 2010 SP1 a pro uP z AVR Studio 5.

Všechny celočíselné proměné (včetně typu `char`) se mohou vyskytovat ve dvou typech: se znamínkem (`signed`) a bez znamínka (`unsigned`). Proměné se znamínkem mohou obsahovat kladná i záporná čísla (samozřejmě včetně nuly). Naopak proměné bez znamínka mohou obsahovat pouze kladná čísla a nulu. Díky tomu jsou ale schopné pojmout dvakrát větší číslo než proměné bez znamínka. Normálně jsou všechny proměné se znamínkem. Potřebujeme-li proměnou bez znaménka, musíme ji při jejím vytváření uvodit slovem `unsigned`.

Desetinné proměné (`float` a `double`) jsou vždy `signed`, nikdy nemohou být `unsigned`!

  Základní datové typy:
  ||= Název =||= Popis =||||= Velikost \\ [bajty] =||||= Rozsah =||
  ||  ||  || PC || uP || PC || uP ||
  ||  `bool`  || typ složící pro logické operace ||  1  ||  1^[#note_bool 1] [=#note_back_bool]^  |||| může nabývat pouze hodnot 1 (`true`) nebo 0 (`false`) ||
  ||  `char`  || typ sloužící pro ukládání znaků ||||  1  |||| `signed`: -128 až 127 \\ `unsigned`: 0 až 255 ||
  ||  `short`  || celé číslo ||||  2  |||| `signed`: -32,768 až 32,767 \\ `unsigned`: 0 až 65,535 ||
  ||  `int`  || celé číslo ||  4  ||  2  || `signed`: -2,147,483,648 až 2,147,483,647 \\ `unsigned`: 0 až 4,294,967,295 || `signed`: -32,768 až 32,767 \\ `unsigned`: 0 až 65,535 ||
  ||  `long`  || celé číslo ||||  4  |||| `signed`: -2,147,483,648 až 2,147,483,647 \\ `unsigned`: 0 až 4,294,967,295 ||
  ||  `long  long int` || celé číslo ||||  8  |||| `signed`: -9,223,372,036,854,775,808 až 9,223,372,036,854,775,807 \\ `unsigned`: 0 až 18,446,744,073,709,551,615 ||
  ||  `float`  || desetinné číslo ||||  4  |||| ±3,4 * 10 ^ ±38 ^ (s přesností na 7 číslic) ^[#note_float 2] [=#note_back_float]^ ||
  ||  `double`  || desetinné číslo ||  8  ||  4  || ±1.7 * 10 ^±308^ (s přesností na 15 číslic) || ±3,4 * 10 ^±38^ (s přesností na 7 číslic) ||
  ||  `long double`  || desetinné číslo ||  8  ||  4  || ±1.7 * 10 ^±308^ (s přesností na 15 číslic) || ±3,4 * 10 ^±38^ (s přesností na 7 číslic) ||

Dále se proměné dělí na tzv lokální a globální. Globální proměné jsou vytvořené na začátku programu a jsou "viditelné" v celém programu. Naproti tomu lokální proměné se vytvářejí uvnitř funkcí a jsou "viditelné" pouze ve funkci, ve které byly vytvořeny. Jejich nevýhodou je, že jakmile funkce skončí, všechny její proměné zaniknou a ztrácí data. Obecně platí, že vytvořím-li proměnou uvnitř složených závorek, proměná zaniká v okamžiku kdy program dorazí k uzavírající složené závorce daného páru. Přesto ovšem doporučuji globální proměné nepoužívat (vysvětlím u fukcí).

'''Doporučení: ''' Pojmenovávejte proměné podle toho, co do nich ukládáte! Budete-li mít v programu 26 proměných pojmenovaných podle abecedy `a` až `z`, nevyzná se v tom nikdo jiný a za chvilku ani vy ne. prot například počítám-li s kruhem, budu mít proměné pojmenované `obsah`, `obvod` a `prumer`. Dále aby jste se vyhnuli problémům, používejte v názvech proměných pouze písmena anglické abecedy, podtržítko ( `_` ) a číslice (název ale nikdy NESMÍ číslicí začínat!).

'''Upozornění: ''' C++ rozlišuje velikost písmen. To znamená, že proměná `a` je jiná proměná než `A`

{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  //globalni promene typu int
  int napeti = 0; //se znamenkem 
  unsigned int prumer = 4; //bez znamenka

  int main()
  {
      //lokalni promene, dostupne pouze ve funkci main
      float obvod = 3.14 * prumer;
      double obsah; /* Zde jsem sice vytvoril promenou obsah, ale nepriradil jsem ji zadnou vychozi hodnotu.
          To doporucuji nikdy nedelat, i kdyz hodnotu muzu priradit dodatecne (viz dalsi radek). */
      obsah = (3.14 * (prumer * prumer)) / 4;
      napeti = 5;
      char ch = 'a'; /* znakove konstanty piseme do apostrofu
          kdybychom na apostrofy zapomeli, prekladac by se snazil do promene ch ulozit hodnotu promene a
          ktera ovsem neexistuje. to by vedlo k chybe a program by nesel prelozit. */
      //dalsi kod
  }
  }}}
}}}

[=#chapter_pole]
=== pole ===
Potřebuji-li pracovat s více hodnotami stejného typu (nejen datový typ, ale i stejný "význam"), použiji pole. V podstatě se jedná o několik proměných se steným názvem, rozlišených číslem (indexem). \\
Pole vytvoříme stejně jako normální proměnou, ale za její jméno napíšeme do hranatých závorek `[]` velikost pole (kolik bude mít prvků). Počet prvků pole nelza za běhu programu měnit. K prvkům pole potom přistupujeme tak, že napíšeme jméno pole následované opět hranatou závorkou s číslem prvku, se kterm chceme pracovat. '''Pozor: ''' prvky jsou číslované od 0. Vytvoříme-li tedy pole 10 prvků, bude mít první prvek číslo 0 a poslední číslo 9. \\
Pole si můžeme představit jako tabulku s jedním sloupcem a `n` (počet prvků pole) řádky. Můžeme ale mít i pole mající více rozměrů. Dvojrozměrné pole je tabulka mající `n` řádků a `m` sloupců. Při přístupu k jejím prvkům pak indexujeme napřeď řádek, potom sloupec. Trojrozměrné pole si můžeme představit jako kvádr složený z malých krychliček z nichž každá představuje jeden prvek pole. Krychličky jsou pak indexované podle jejich Xové, Ypsilonové a Zetové souřadnice v kvádru. U čtyř a více rozměrových polí už normálním lidem selhává přdstavivost :-) \\ Pozor, u vícerozměrných polí velmi rychle narůstá paměť potřebná k uložení pole. Mám-li jednorozměrné pole typu `int` (na PC, kde int má 4 bajty) o deseti prvcích, pak zabírá 40 bajtů paměti. Dvojrozměrné pole 10 x 10 prvků už ale zabírá 400 bajtů a třírozměrné 10 x 10 x 10 dokonce 4000 bajtů!
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  double pole1[15]; //vytvoreni pole 15 promenych typu double s nazvem pole1
  int pole2[4] = {2, 7, 8, -14}; //vytvoreni pole 4 promenych typu int s nazvem pole2 a jejich inicializace
  char pole3D[4][5][2]; //vytvoreni trirozmerneho pole typu char

  /*
  int velikost = 10;
  int pole[veikost];
  Toto NELZE provest, pocet prvku v poli musime pri jeho vytvareni zadat cislem!
  */
  
  // ...

  pole1[13] = 16.715; // prirazeni hodnoty 16.715 do predposledniho prvku (prvku s indexem 13) pole1

  int i = 2;
  ++pole2[i]; //zvetseni hodnoty o jednu prvku s indexem i (2) pole pole2

  pole3D[1][1][0] = 'a';

  // ...
  }}}
}}}
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_operatory]
== Operátory ==
 * Aritmetické

    ||  `a + b`  || sčítání ||
    ||  `a - b`  || odcítání ||
    ||  `a * b`  || násobeni ||
    ||  `a / b`  || dělění ^[#note_deleni 3] [=#note_back_deleni]^ ||
    ||  `a % b`  || zbytek po celočíselném dělení (`8 % 3 = 2`) ||
    ||  `++a`^[#note_inkrementace 4] [=#note_back_inkrementace]^  || inkrementace (zvětšení o jednu) proměné `a` (jinak řečeno `a = a + 1`) ||
    ||  `--a`  || dekrementace (zmenšení o jednu) proměné `a` (jinak řečeno `a = a - 1`) ||
    ||  `-a`  || unární mínus ( `a * (-1)` ) ||

 * Bitové
      {{{
      #!div class="wikipage"
      {{{#!td align="center"
        `a & b`  
      }}}
      {{{#!td
        bitový součin\\
          příklad:
          ||  `a`  || 10010110,,2,, ||
          ||  `b`  || 10111011,,2,, ||
          ||  `a & b`  || 10010010,,2,, ||
      }}}
      |----
      {{{#!td
        `a | b`  
      }}}
      {{{#!td
        bitový součet\\
          příklad:
          ||  `a`  || `10010100`,,2,, ||
          ||  `b`  || `10100001`,,2,, ||
          ||  `a | b`  || `10110101`,,2,, ||
      }}}
      |--------------------
      {{{#!td align="center"
        `a ^ b`  
      }}}
      {{{#!td
        bitový exklusivní součet\\
          příklad:
          ||  `a`  || `10010110`,,2,, ||
          ||  `b`  || `10100011`,,2,, ||
          ||  `a ^ b`  || `00110101`,,2,, ||
      }}}
      |--------------------
      {{{#!td align="center"
        `a << b`  
      }}}
      {{{#!td
        bitový posun doleva\\
        každý bit proměné `a` se posune o `b` pozic doleva; levé byty, které se už do proměn= `a` nevejdou, se zahodí; zprava se do proměné `a` nasouvají nuly\\
        prakticky to znamená `a * 2`^`b`^
          příklad:
          ||  `a`  || `00000000 10010100`,,2,, ||   `150`,,10,, ||
          ||  `b`  || `00000000 00000100`,,2,, ||   `4`,,10,, ||
          ||  `a << b`  || `00001001 01000000`,,2,, ||   `2400`,,10,, ||
      }}}
      |--------------------
      {{{#!td align="center"
        `a >> b`  
      }}}
      {{{#!td
        bitový posun doprava\\
        každý bit proměné `a` se posune o `b` pozic doprava; pravé byty, které se už do proměn= `a` nevejdou, se zahodí; zleva se do proměné `a` nasouvají nuly\\
        prakticky to znamená `a / 2`^`b`^
          příklad:
          ||  `a`  || `10010100`,,2,, ||   `150`,,10,, ||
          ||  `b`  || `00000100`,,2,, ||   `4`,,10,, ||
          ||  `a >> b`  || `00001001`,,2,, ||   `9`,,10,, ||
      }}}
      |--------------------
      {{{#!td align="center"
        `~a`  
      }}}
      {{{#!td
        negace\\
          příklad:
          ||  `a`  || `10010100`,,2,, ||
          ||  `~a`  || `01101011`,,2,, ||
      }}}
      }}}
      Příklad nastavení jednotlivých bitů výstupního portu C:
      [[BR]]
      `PORTC |= (1 << 1) | (1 << 3);`  bity 1 a 3 nastaví na jedničku v ostatních bitech ponechá původní hodnotu
      [[BR]]
      `PORTC &= ~((1 << 1) | (1 << 3));`  bity 1 a 3 nastaví na nulu v ostatních bitech ponechá původní hodnotu
      [[BR]]
      {{{#!html
        <div style = "color: red">
          Bitové operátory nelze aplikovat na desetinná čísla (proměné typu `float` a `double`)!
        </div>
      }}}

 * Logické

   Používají se v podmínkách pro slučování více výrazů.
   ||  `a && b`  || logický součin - výraz je pravdivý, pokud oba výrazy `a` i `b` jsou pravdivé ||
   ||  `a || b`  || logický součet - výraz je pravdivý, pokud alespoň jeden z výrazů `a` nebo `b` je pravdivý ||
   ||  `!a`  || negace - výraz je pravdivý právě tehdy, pokud výraz `a` není pravdivý a naopak||

 * Porovnávací

   Používají se téměř výhradně v podmínkách.
   ||  `a == b`  || je pravda, pokud se hodnota proměné `a` rovná hodnotě proměné `b` ||
   ||  `a != b`  || je pravda, pokud se hodnota proměné `a` NErovná hodnotě proměné `b`  ||
   ||  `a < b`  || je pravda, pokud je hodnota proměné `a` menší než hodnota proměné `b` ||
   ||  `a > b`  || je pravda, pokud je hodnota proměné `a` větší než hodnota proměné `b` ||
   ||  `a <= b`  || je pravda, pokud je hodnota proměné `a` menší nebo rovna hodnotě proměné `b` ||
   ||  `a >= b`  || je pravda, pokud je hodnota proměné `a` větší nebo rovna hodnotě proměné `b` ||

 * Přiřazovací

   ||  `a = b`  || přiřazení hodnyty proměné b do proměné `a` ||
   ||  `a += b`  || zvětšení hodnoty proměné `a` o hodnotu proměné `b` (jinak řečeno `a = a + b`) ||
   ||  `a -= b`  || zmenšení hodnoty proměné `a` o hodnotu proměné `b` (jinak řečeno `a = a - b`) ||
   ||  `a *= b`  || vynásobení hodnoty proměné `a` hodnotou proměné `b`, výsledek se uloží zpět do proměné `a` (jinak řečeno `a = a * b`) ||
   ||  `a /= b`  || vydělění hodnoty proměné `a` hodnotou proměné `b`, výsledek se uloží zpět do proměné `a` (jinak řečeno `a = a / b`) ||
   ||  `a %= b`  || vypočítá se zbytek po dělění proměné `a` proměnou `b` a uloží se do proměné `a` (jinak řečeno `a = a % b`) ||
   ||  `a &= b`  || provede si bitový součin proměné `a` a `b` a výsledek se uloží do proměné `a` (jinak řečeno `a = a & b`) ||
   ||  `a |= b`  || provede si bitový součet proměné `a` a `b` a výsledek se uloží do proměné `a` (jinak řečeno `a = a | b`) ||
   ||  `a ^= b`  || provede si bitový exlusivní součin proměné `a` a `b` a výsledek se uloží do proměné `a` (jinak řečeno `a = a ^ b`) ||
   ||  `a <<= b`  || proměná `a` se posune o `b` bitů doleva (jinak řečeno `a = a << b`) ||
   ||  `a >>= b`  || proměná `a` se posune o `b` bitů doprava (jinak řečeno `a = a >> b`) ||

  [=#chapter_priorita_operatoru]
  === Priorita operátorů ===
    Co se ovšem stane, pokud máme v rámci jednoho výrazu výce operátorů? Operátory mají různou prioritu (některé mají přednost před jinými) podle následující tabulky (čím nižší úroveň, tím vyšší priorita daného operátoru). Z pravidla je priorita stejná, jak v matematice. Pokud je ve výrazu více operátorů se stejnou prioritou, postupuje se zpravidla z leva do prava.

    ||= úroveň =||= operátor =||= popis =||
    ||  2  || `() [] ++ --` || postfix ||
    ||  3  || `++ -- ~ ! sizeof` || prefix ||
    ||  3  || `+ -` || unární mínus (unární plus je v podstatě v podstatě nesmysl) ||
    ||  6  || `* / %` || násobení, dělění ||
    ||  7  || `+ -` || sčítání, odčítání ||
    ||  8  || `<< >>` || bitový posuv ||
    ||  9  || `< > <= >=` || porovnání velikosti ||
    ||  10  || `== !=` || rovnost, nerovnost ||
    ||  11  || `&` || bitový součin ||
    ||  12  || `^` || bitový exklusivní součer ||
    ||  13  || `|` || bitový součet ||
    ||  14  || `&&` || logický součin ||
    ||  15  ||`||` || logický součet ||
    ||  17  || `= *= /= %= += -= >>= <<= &= ^= |=` || přiřazovací operátory ||

    Pokud si prioritou nejsem jistý, uzavřu podvýrazy mající přednost do kulatých závarek `()` jak v matematice. \\
    Jak jste si asi všimly, nejsou v tabulce prioryty uvedeny všechny úrovně. To proto, že ne všechny operátory jsou na této stránce uvedeny a nechci Vám zbytečně zamotat hlavu. Pokud by někdo měl zájem o kompletní seznam operátorů, doporučuji [[http://en.wikipedia.org/wiki/Operators_in_C_and_C%2B%2B|wiki]] nebo [[http://cplusplus.com/doc/tutorial/operators|cplusplus.com]] (zde jsou i příklady použití). \\
      P.S. Oba odkazy vedou na anglicky psané stránky.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_podminka]
== Podmínka ==
Neboli větvení programu. Umožňuje na základě hodnoty nějákého výrazu rozhodnout, které bloky kódu se provedou, případně neprovedou.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  if (/*podmiňovací výraz*/)
  {
      //blok příkazů, který se provede pokud je podmínka splněná
  }
  else
  {
      //blok příkazů, který se provede pouze pokud podmínka neplatí
  }
  //zbytek kódu, který se provede nezávisle na podmínce
  }}}
}}}
Větev `else` není povinná. \\
Je-li potřeba na základě různých hodnot jedné proměné provést různé operace, je možné navěsit za sebe více podmínek.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  if (/*podmiňovací výraz 1*/)
  {
      //blok příkazů 1
  }
  else if (/*podmiňovací výraz 2*/)
  {
      //blok příkazů 2
      //provede se pouze pokud výraz 1 neplatí, ale platí výraz 2
  }
  else if (/*podmiňovací výraz 3*/)
  {
      //blok příkazů 3
      //provede se pokud platí pouze výraz 3
  }
  else
  {
      //blok příkazů 4
      //provede se pouze pokud žádný z předchozích výrazů neplatí
  }
  }}}
}}}
Podmínky je také možné vnořovat.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  if (/*podmiňovací výraz 1*/)
  {
    //kód zde se provede pokud platí první podmínka
    if (/*podmiňovací výraz 2*/)
    {
        //tento blok kódu se provede pouze pokud jsou obě podmínky splněné
    }
    else
    {
        //tento kód se provede pouze pokud platí první a neplatí druhá podmínka
    }
    //tento kód se provede pokud platí první podmínka, na druhé vůbec nezávisí
  }
  //tento kód není závislý na žádné podmínce
  }}}
}}}
[[br]]
{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  if (a == 10) //pokud proměná a má hodnotu 10
  {
      a = 0; //přiřaď do proměné a hodnotu 0
  }
  else
  {
      a = a + 1; //jinak hodnotu proměné a zvětši o 1
  }
  }}}
}}}
Pro pokročilejší: \\
  Jakýkoli výraz v podmínce se převádí na číslo. Pokud je výsledek výrazu 0, podmínka není splněná. Naopak podmínka je splněná pro jakékoli číslo různé od 0.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_switch]
== Příkaz switch ==
`switch` se používá, pokuď potřebujeme na základě hodnoty jedné proměné rozhodnout, co bude program dělat.stejného výsledku se dá dosáhnout pomocí `if`/`else`, ale `switch` je elegantnější.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  switch(/*promena podle ktere se rozhoduje*/)
  {
  case /*hodnota 1*/:
      /* prikazy, ktere se provedou pokud hodnota ridici promene odpovida hodnote napsane za case
      prikazy mohou byt pres vice radku */
      break; /*prikaz ukoncujici navesti case; po tomto prikazu se provede prvni prikaz za slozenou zavorkou uzavirajici switch
          kdyby tu break nebylo, k zadnemu skoku nedojde a zacnou se provadet prikazy za nasledujicim case*/

  case /*hodnota 2*/:
      //prikazy
      break;

  // ...

  case /*hodnota n*/:
      // prikazy
      break;

  default: //kod za default: se provede pokud hodnota ridici promene neodpovida zadnemu case
      // prikazy
      break;
  }
  }}}
}}}
`switch` se nedá použít k porovnávání dvou proměných, hodnota vsech `case` včetně `default` musí být konstanta. \\
'''Pozor: ''' `case` fungují pouze jako jakási návěští, na které program skočí po `switch` a od nich pokračuje dál. Další `case` běh prgramu nijak neovlivní a pokračuje se příkazy za ním následujícími, dokud se nenarazí na `break;` nebo `switch` neskončí. Toho se dá využít například potřebujeme-li pro více hodnot řídící proměné provést stejnou akci.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_for]
== Cyklus `for` ==
Používá se pokud chceme nějáký kus kódu několikrát opakovat a víme kolikrát. Například mám tabulku `n` hodnot a potřebuji každou hodnotu zvětšit o 1.
Aby mohl cyklus počítat kolikrát už proběhl a kolikrát má ještě proběhnout, potřebuje tzv. řídící proměnou.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  for (/*inicializace/*; /*podmínka*/; /*aktualizace řídící proměné*/)
  {
      //blok kódu, který se má opakovat
  }
  }}}
}}}
`inicializace` typicky definice a inicializace řídící proměné; provádí se pouze jednou před prvním provedením cyklu\\
`podmínka` se kontroluje před každým provedením cyklu; cyklus se provádí tak dlouho, dokud podmínka platí (tzn. nemusí se provést ani jednou)\\
`aktualizace řídící proměné` provádí se na konci každého průchodu cyklem\\
{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  for (int i = 0; i < 10; ++i)
  {
      pole[i] += 1;
  }
  }}}
}}}
Co se valstně děje?
 * na začátku cyklu se vytvoří proměná `i` s hodnotou 0
 * zkontroluje se podmínka: je-li proměná i menší než 10, cyklus se provede \\
   neplatí-li podmínka (proměná `i` má hodnotu 10 nebo větší), cyklus skončí a program pokračuje prvním příkazem za tělem cyklu (za uzavírající složenou závorkou)
 * provedou se příkazy v tělě cyklu \\
   prvek `i` pole `pole` se inkrementuje (jeho hodnota se zvedne o 1)
 * provede se `++i` - inkrementace proměné `i`
 * cyklus se vrátí na začátek na testování podmínky
Další velmi časté využití cyklu `for` je pro vytvoření tzv. nekonečné smyčky:
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  for (;;)
  {
      //blok kódu, který se má opakovat do nekonečna ( = do ukončení programu )
  }
  }}}
}}}
Stejně jako u podmínky, je možné mít v sobě vnořených několik cyklů.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_while]
== Cyklus `while` ==
Používá se, pokud potřebujeme nějáký kus kódu opakovat dokud platí nějáká podmínka, ale nevíme kolikrát to bude. Typické použití například čekání, dokud uživatel nezmáčkne nějáké tlačítko.
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  while (/*podmínka*/)
  {
      //blok kódu, který se má opakovat
  }
  }}}
}}}
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_do-while]
== Cyklus `do-while` ==
Velmi podobný cyklu `while`, ovšem s tím rozdílem, že testovaná podmínka leží až na konci cyklu. V praxi to znamená, že tělo cyklu se vždy alespoň jednou provede (což se u cyklu while stát nemusí).
{{{
#!div style="font-size: 105%"
  Syntaxe:
  {{{#!cpp
  do
  {
      //blok kódu, který se má opakovat
  } while (/*podmínka*/);
  }}}
}}}
!NEZAPOMENTĚ ZA `WHILE()` ;
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_break_continue]
== Příkazy break a continue ==
Příkazy `break;` a `continue;` se používají uvnitř cyklů k ovlivnění jejich chodu.
 * Příkaz `break;` okamžitě přeruší provádění cyklu. Po `break;` se provede první příkaz následující za složenou závorkou uzavírající tělo cyklu.
 * Příkaz `continue;` přeskočí zbytek příkazů v těle cyklu. V cyklu `while` nebo `do-while` skočí na testování řídící podmínky. V cyklu `for` se ještě před testováním řídící podmínky provede aktualizace řídící proměné.
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_funkce]
== Funkce ==
Kdybychom  měli celý program psát příkaz po příkazu tak jak jdou za sebou, byl by delší program za chvilku hrozně nepřehledný. Navíc určité kusy kódu by se často opakovaly, protože prostě často je potřeba dělat stejnou věc na různých místech programu. \\
Způsob jak to udělat lépe jsou právě funkce. Prostě vezmeme několik vzájemně souvisejících příkazů, dělajících dohromady nějakou konkrétní věc a zapouzdříme je do funkce. Když pak v programu potřebujeme tu věc provést, prostě zavoláme danou funkci a je to. \\
Při volání můžeme funkci předat nějáké parametry a funkce nám může nějaký parametr vrátit. \\
Na příklad potřebujeme na různých místech programu počítat `a`^`n`^ (pro jednoduchost řekněme že `n` jsou celá kladná čísla včetně nuly). Na to v C++ neexistuje operátor, proto si na to musíme napsat vlastní funkci.
{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  //funkce umocni pro vypocet vyrazu (a na n)
  double umocni (double a, unsigned int n) /* zde jsme si vytvorili funkci jmenem umocni; funkce vraci cislo typu double;
      funkci predavame dva parametry:
       - cislo typu double, se kterym ve funkci pracujeme jako s promenou a; promena a je lokalni (odnikud odjinud nez z funkce umocni neni videt)
       - cislo typu unsigned int, ve funkci jako lokalni promena n  */
  { //vse co je v techto slozenych zavorkach se naziva telo fukce a provede se pokazdekdyz funkci zavolame
      double vysledek = a; //vytvorili jsme si lokalni promenou vysledek a inicializovali ji hodnotou promene a
      if ( n == 0 ) //podminka, obsah nasledujicich slozenych zavorek se provede pouze pokud je v promene n nula
      {
          return 1; /* prikaz return okamzite ukonci provadeni funkce, ma-li funkce vracet hodnotu, musi byt tato hodnota za return napsana
              (v tomto pripade jedna, nebot cokoli na nultou je jedna) */
      }
      for(unsigned int i = 0; i != (n - 1); ++i) //cyklus pro promenou i od nuly do hodnotu n mene jedna
      {
          vysledek *= a; //nasobeni promene vysledek promenou a
      }
      return vysledek; //konec funkce; funkce zde vraci hodnotu promene vysledek
  }

  int main()
  {
      double mocnenec = 4;
      unsigned int mocnitel = 3;
      double kolik = 0;
      //...
      kolik = umocni(mocnenec, mocnitel); /* zde volame nasi funkci umocni a jako parametry ji predavame hodnoty promenych mocnenec a mocnitel
          funkce nam vrati spocitanou hodnotu (mocnenec na mocnitel), kterou si ulozime do promene kolik */
  }
  }}}
}}}
Počet parametrů, které do funkce vstupují závisí pouze na tom, jak napíšeme její hlavičku. Funkce nemusí brát žádné parametry (pak budou kulaté závorky v hlavičce funkce když ji vytváříme, ají za jménem funkce když ji voláme, prázdné, ale napsat se tam musí). Ale může jich brát libovolně mnoho (ikdyž vypisovat 150 proměných bude asi docela vopruz). \\
Trošku omezení jsme u návratové hodnoty funkce. Funkce může vracem maximálně jednu proměnou (to znamená žádnou, nebo jednu). Pokuď funkce žádnou hodnotu nevrací, je typu `void` (v některých textech se tyto funkce označují jako procedury).
{{{
#!div style="font-size: 105%"
  Příklad:
  {{{#!cpp
  void cekej_100ms() //teto funkci nemuzeme predat zadne parametry a nic nam nevraci
  {
      // ...
  }
  }}}
}}}
Stejně jak u proměných, doporučuji pojmenovávat funkce podle toho co dělají.\\
Z matematiky víme, že výstup funkce závisí pouze na jejím vstupu. Aby to byla pravda, nesmí funkci ovlivňovat žádné jiné faktory. V našem případě to znamená, že návratová hodnota funkce závisí pouze na parametrech, které funkci předáme (toto se samozřejmě netýká funkcí, po kterých chceme například vracet kód uživatelem stisknuté klávesy apod.). Proto by do funkce neměly zasahovat takové věci jako globální proměná (samozřejmě existují vyjímky, kdy vyhnout se použití globální proměné ve funkci je prakticky nerealizovatelné). A nemáme-li ve funkcích používat globální proměné, pak není důvod je mít, jak už jsem psal výše.

[=#chapter_rekurzivni_funkce]
=== Rekurzivní funkce ===
Uvnitř funkce mohu volat jiné funkce. Speciální případ je, když funkce ve svém těle volá sama sebe. Takovéto funkci se pak říká rekurzivní. Rekurzivní funkce se dají využít například pro vše zmíněný výpočet mocniny, faktoriálu, nebo třeba pro setřídění pole podle velikosti (samozřejmě to jde i bez rekurze a možná i lépe). Především na mikroprocesorech je ale třeba si uvědomit, že při zavolání každé funkce se někam do paměti ukládá, odkud ta funkce byla volána, aby se tam program po dokončení volané funkce mohl vrátit. Budu-li tedy mít funkci, která uvnitř svého těla volá sama sebe, a to celé se mi opakuje 100x, budu mít v paměti uložených 101 návratových adres (100x rekurze + odkud byla funkce poprvé zavolána). To se na PC nějak přežije (a když ji zavolám 100 000 000?), ale na mikroprocesoru s malou pamětí to povede ke kolabsu programu. A tokovéto chyby se pak velice obtížně hledají. Proto s rekurzí velice opatrně!
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}


[=#chapter_knihovny]
== Knihovny ==
V okamžiku, kdy mám napsáno několik funkcí, zajišťujících například obsluhu nějaké periferie, je vhodné tyto funkce vyjmout z hlavního zdrojového souboru a vytvořit pro ně soubor vlastní (vhodně pojmenovaný). Takto vytvořeným souborům se říká knihovny, nebo hlavičkové soubory. Zpravidla mívají příponu `.h`. K našemu programu pak takovou knhovnu připojíme pomocí příkazu `#include "/*jméno knihovny*/"` (pozor, za tímto řádkem není středník). Od tohoto okamžiku se můžeme chovat jako by celý obsah přiloženého souboru byl napsán v hlavním zdrojovém souboru.\\
Výhodou toho je, že takto vytvořenou knihovnu můžeme poté použít ve více programech a nemusím funkce do každého zvlášť kopírovat. Dále to zvedá přehlednost kódu - je-li dlouhý kód rozdělen po kratších kouscích do více souborů, lépe se čte (tedy pokud je rozdělení smysluplné - každý soubor se kompletně stará o jednu věc).\\
Standardní knihovny se připojují pomocí `#include </*jméno knihovny*/>^[#note_include 5] [=#note_back_include]^`.\\
Pro seznam standardních knihoven na PC doporičiji stránky http://cplusplus.com/reference/. Jsou sice anglicky, ale najdete zde kompletní standardní knihovny i s příklady použití.\\
Nejpoužívanější knihovny na mikroprocesorech atmel:
||= knihovna =||= popis =||
|| avr/io.h || Pojmenování registrů procesoru, první soubor který se připojuje ||
|| avr/interrupt.h || Obsluha přerušení ||
|| math.h || knihovna matematických funkcí; v AVR Studiu 5 nezbytná pro funkci knihovny delay ||
|| util/delay.h || knihovna obsahující funkce pro tzv. bussy wait (prostě pro čekání určitý čas) ||
|| avrlib || Soubor knihoven pro mikroprocesory atmel napsaný u Nás na domečku; ke stažení [[http://technika.junior.cz/trac/browser/avrlib|zde]] na tracu||
{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}



[[br]]
----
^1^ [=#note_bool] Je li program vhodně optimalizován (záležitost kompilátoru, ne programátora), může `bool` zabírat jen jeden bit.
{{{
#!div align="right"
  [#note_back_bool Zpět]
}}}


^2^ [=#note_float] Paměť vyhrazená pro typ `float` nebo `double` je rozdělená na 3 části. První část je znaménko (1 bit /nejvyšší/: 0 pro kladné číslo, 1 pro záporné; označení `sign`), druhá `exponent` v rozsahu 0 až `max_exp` a třetí desetinné číslo v rozsahu od 0 do 1 (`fraction`). Výsledné číslo je pak dáno rovnicí `n = (-1)`^`sign`^ `* (1 + fraction)`^`((max_exp / 2) - exponent)`^. Přesnost čísla je pak dána počtem bitů reprezentující desetinné číslo. Počet bitů exponentu udává maximální možnou hodnotu čísla. To umožňuje těmto datovým typům vyjadřovat jak velmi malá, tak velmi velká čísla. Na druhou stranu se předpokládá, že mám-li číslo řádově 10^7^, jsou desetinná místa v porovnání k velikosti celé části čísla zanedbatelná. Tyto typy tedy umí pracovat i s velmi velkými čísly, ale pracují pouze s číslicemi sedmi (`float`) nebo patnácti (`double`) nejvyšších řádů daneého čísla. Podrobněji rozebráno na [[http://en.wikipedia.org/wiki/Double_precision_floating-point_format|wiki]] (anglicky).
{{{
#!div align="right"
  [#note_back_float Zpět]
}}}


^3^ [=#note_deleni] Dělím-li dvě celá čísla (celočíselné proměné - v podstatě cokoliv mimo typů `float` a `double`), je výsledkem vždy celé číslo, nezávisle na typu proměné, do které výsledek ukládám. Pokud potřebuji mít výsledek desetinný, musí být dělenec nebo dělitel (nebo samozřejmě oba) také desetinné číslo.
{{{
#!div style="font-size: 105%"
  příklad:
  {{{#!cpp
  int A = 14;
  int B = 4;
  int C = 0;
  double D = 0;
  C = A / B;
  //hodnota proměné C je zde 3
  D = A / B;
  //hodnota proměné d je zde také 3, neboť a i b jsou typu int
  D = A / double(B);
  //proměnou B jsme přetypovali na double, tudíž proběhlo desetinné dělení a D = 3.5

  //stejně tak platí:
  D = 14 / 4; //D = 3
  D = 14 / 4.0; //D = 3.5 -> 4.0 je desetinné číslo
  }}}
}}}
{{{
#!div align="right"
  [#note_back_deleni Zpět]
}}}


^4^ [=#note_inkrementace] Operátor `++` (platí také pro `--`) se dá napsat dvěma způsoby:
 * `++a` kdy se napřed proměná `a` zvětší o jedna a tato nová hodnota se poté použije do výrazu (za předpokladu že je operátor součástí rozsáhlejšího výrazu) \\
   tomuto se říká "preinkrement"
 * `a++` kdy se do výrazu použije původní hodnota proměné `a` a teprve potom se proměná `a` inkrementuje \\
   tomuto se říká "postinkrement" \\
   postinkrement doporučuji nepoužívat, protože v některých případech může trvat dlouho a zabrat hodně paměti.
{{{
#!div align="right"
  [#note_back_inkrementace Zpět]
}}}


^5^ [=#note_include] Rozdíl mezi uvozavkami a ostrými závorkami je v cestě, kde překladač knihovnu hledá. Ostré závorky hledá tam kde je nainstalovaný, pro uvozavky začíná v adresáři souboru ve kterém na `#include` narazil. Můžu samozřejmě do obou napsat absolutní cesty, ale to krajně nedoporučuji, protože otevřete-li si někdy daný projekt na jiném počítači (například z flashky), pravděpodobně se Vám ho nepodaří skompilovat, neboť Vám nebudou sedět cesty.
{{{
#!div align="right"
  [#note_back_include Zpět]
}}}


{{{
#!div align="right"
  [#chapter_obsah Zpět na obsah]
}}}
