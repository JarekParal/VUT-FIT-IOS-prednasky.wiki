# Základy programování

V této části se seznámíme se základy programovacího jazyka C/C++. Povíme si něco o proměnných, podmínkách, cyklech atd.

## Co je to program

Program je posloupnost příkazů, které musí počítač vykonat, aby splnil danou úlohu. My jako programátoři musíme vymyslet a zapsat program tak, aby vykonal co chceme. U počítačů je ovšem jeden problém, dělají totiž přesně to, co jim naprogramujeme a ne to co bychom chtěli.

## Komentáře

Občas je dobré připsat si ke kódu poznámky, abychom časem věděli, proč jsme co napsali. V C++ jsou dva způsoby jak psát komentáře:
 
 * `//` Tyto dvě lomítka uvozují komentář, trvající do konce řádku. Jakýkoli text od těchto dvou lomítek do konce řádku je komentář a na překlad a běh programu nemá vůbec žádný vliv
 * `/* ... */` Tento styl komentáře je použitelný pro rozsáhlejší poznámky, neboť uvozovací sekvence `/*` může ležet klidně třeba 200 řádků před ukončovacím `*/`
 
Kromě poznámek mají komentáře ještě jednu důležitou funkci. Při ladění programu se často stává, že potřebujeme aby se určitý již napsaný kus kódu prostě neprovedl. Jedna možnost, jak toho dosáhnout je tento kus kódu prostě ze zdrojového souboru vyjmout (případně si ho uložit do jiného souboru, abychom o něj nepřišli). To je ale nešikovné. Lepší je daný kus kódu takzvaně zakomentovat. Prostě ho označíme jako komentář a kompilátor ho při překladu bude ignorovat.


## Proměnná

 


 Základní datové typy:
 
| Název            | Popis                            | Velikost [bajty] |  Rozsah                                                                    |
| :------------    | -------------------------------- | :--------------: | -------------------------------------------------------------------------- |
| `bool`           | typ složící pro logické operace  | 1                | může nabývat pouze hodnot 1 (`true`) nebo 0 (`false`)                      |
| `char`           | typ sloužící pro ukládání znaků  | 1                | `signed`: -128 až 127 \ `unsigned`: 0 až 255                               |
| `short`          | celé číslo                       | 2                | `signed`: -32,768 až 32,767 \\ `unsigned`: 0 až 65,535                      |
| `int`            | celé číslo                       | 4                | `signed`: -2,147,483,648 až 2,147,483,647 \\ `unsigned`: 0 až 4,294,967,295 |
| `long`           | celé číslo                       | 4  | `signed`: -2,147,483,648 až 2,147,483,647 \\ `unsigned`: 0 až 4,294,967,295 |
| `long  long int` | celé číslo                       | 8  | `signed`: -9,223,372,036,854,775,808 až 9,223,372,036,854,775,807 \\ `unsigned`: 0 až 18,446,744,073,709,551,615 |
| `float`          | desetinné číslo                  | 4  | ±3,4 * 10 ^ ±38 ^ (s přesností na 7 číslic)                                              |
| `double`         | desetinné číslo                  | 8  | ±1.7 * 10 ^±308^ (s přesností na 15 číslic)                                              |
| `long double`    | desetinné číslo                  | 8  | ±1.7 * 10 ^±308^ (s přesností na 15 číslic)                                              |

