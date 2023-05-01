Az alkalmazáson elvégzett manuális tesztek:

Tevékenység: Rossz felhasználónév/jelszó kombináció megadása
Elvárt eredmény: “User not authorized” label megjelenítése
Valós eredmény: “User not authorized” label megjelenítése
Megfelelő?: igen
Időpont 2023.04.29. 16:30

Tevékenység: Jó felhasználónév/jelszó kombináció megadása
Elvárt eredmény: MainWindow indulása
Valós eredmény: MainWindow indulása
Megfelelő?: igen
Időpont 2023.04.29. 16:31

Tevékenység: User list gombra kattintás
Elvárt eredmény: Userek listázása listboxban
Valós eredmény: Userek listázása listboxban
Megfelelő?: igen
Időpont 2023.04.29. 16:32

Tevékenység: User kijelölése listboxban, Modify gombra kattintás
Elvárt eredmény: User űrlap megjelenítése kitöltve a user adataival
Valós eredmény: User űrlap megjelenítése kitöltve a user adataival
Megfelelő?: igen
Időpont 2023.04.29. 16:32

Tevékenység: User módosításakor email cím kitörlése, Modify user gombra kattintás
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Something went wrong. Please try again” felirat megjelenítése
Megfelelő?: igen
Komment: A hibaüzenet nem írja le, hogy mi a probléma
Időpont 2023.04.29. 16:34

Tevékenység: User módosításakor admin box kipipálása, Modify user gombra kattintás
Elvárt eredmény: Megerősítés kérése
Valós eredmény: “Are you sure you want this user to be an admin?” ablak megjelenítése, “No” gombra kattintva “User succesfully modified” ablak megjelenítése, userek megjelenítése listboxban, a user admin tulajdonsága továbbra is false
Megfelelő?: igen
Komment: az ablak által megjelenített üzenet ellenére a felhasználó továbbra sem admin, az üzenet nem elég pontos
Időpont 2023.04.29. 16:35

Tevékenység: User módosításakor admin box kipipálása, Modify user gombra kattintás
Elvárt eredmény: Megerősítés kérése
Valós eredmény: “Are you sure you want this user to be an admin?” ablak megjelenítése, “Yes” gombra kattintva “User succesfully modified” ablak megjelenítése, userek megjelenítése listboxban, a user admin tulajdonsága true-ra változott
Megfelelő?: igen
Időpont 2023.04.29. 16:37

Tevékenység: Modify user űrlapon Cancel gombra kattintás
Elvárt eredmény: Kezdőképernyő megjelenítése
Valós eredmény: Kezdőképernyő megjelenítése
Megfelelő?: igen
Időpont 2023.04.29. 16:37

Tevékenység: Item list gombra kattintás
Elvárt eredmény: Itemek listázása listboxban
Valós eredmény: Itemek listázása listboxban
Megfelelő?: igen
Időpont 2023.04.29. 16:39

Tevékenység: Item kijelölése listboxban, Modify gombra kattintás
Elvárt eredmény: Item űrlap megjelenítése kitöltve az item adataival
Valós eredmény: Item űrlap megjelenítése kitöltve az item adataival
Megfelelő?: igen
Időpont 2023.04.29. 16:40

Tevékenység: New item gombra kattintás
Elvárt eredmény: Üres Item űrlap megjelenítése
Valós eredmény: Üres Item űrlap megjelenítése
Megfelelő?: igen
Időpont 2023.04.29. 16:40

Tevékenység: Add item gombra kattintás üres űrlapon
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please add the name of the item” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:42

Tevékenység: Add item gombra kattintás egy már létező item névvel az űrlapon
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please adda a unique item name, an item with this name already exists in the database” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:43

Tevékenység: Add item gombra kattintás statisztikák kiválasztása nélkül
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please choose all three statistics” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:44

Tevékenység: Add item gombra kattintás két ugyanolyan statisztika kiválasztásával
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please choose three different statistics” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:44

Tevékenység: Add item gombra kattintás statisztika mennyiség megadása nélkül
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please add numeric value to stat {1/2/3} amount” hibaüzenet(ek) megjelenítése, több esetén egymás után, {1/2/3} a kitöltetlen statisztika száma
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:46

Tevékenység: Add item gombra kattintás statisztika mennyiségnek (számmá nem átalakítható) string érték megadása után
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please add numeric value to stat {1/2/3} amount” hibaüzenet(ek) megjelenítése, több esetén egymás után, {1/2/3} a hibásan kitöltött statisztika száma
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:47

Tevékenység: Add item gombra kattintás slot kiválasztása nélkül
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please choose a slot” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:49

Tevékenység: Add item gombra kattintás material kiválasztása nélkül
Elvárt eredmény: Hibaüzenet megjelenítése
Valós eredmény: “Please choose a material” hibaüzenet megjelenítése
Megfelelő?: igen
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:51

Tevékenység: Add item gombra kattintás helyesen megadott adatokkal
Elvárt eredmény: Item felvétele az adatbázisba
Valós eredmény: “Item added” üzenet, itemek megjelenítése listboxban a megadott itemmel együtt, tehát az item felvétele az adatbázisba megtörtént
Megfelelő?: igen
Időpont 2023.04.29. 16:52

Tevékenység: Item kijelölése és a Delete gombra kattintás
Elvárt eredmény: Megerősítés után item törlése
Valós eredmény: “Are you sure?” ablak megjelenítése, “No” gombra kattintva eltűnik, “Yes” gombra kattintva “Item #{item} deleted” ablak megjelenítése, {item} az item id-ja, majd a userek listázása listboxban
Megfelelő?: igen
Komment: a kezdőképernyő helyett a userek listájára irányít a program itemek törlése során is.
Időpont 2023.04.29. 16:53

Tevékenység: Exit gombra kattintás
Elvárt eredmény: Megerősítés kérése után a program bezárása
Valós eredmény: “Are you sure?” ablak megjelenítése, “No” gombra kattintva eltűnik, “Yes” gombra kattintva a program bezárul
Megfelelő?: igen
Időpont 2023.04.29. 16:55