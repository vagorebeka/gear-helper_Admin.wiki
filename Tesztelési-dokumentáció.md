Az alkalmazáson elvégzett manuális tesztek:

Tevékenység: Rossz felhasználónév/jelszó kombináció megadása<br>
Elvárt eredmény: “User not authorized” label megjelenítése<br>
Valós eredmény: “User not authorized” label megjelenítése<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:30

Tevékenység: Jó felhasználónév/jelszó kombináció megadása<br>
Elvárt eredmény: MainWindow indulása<br>
Valós eredmény: MainWindow indulása<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:31

Tevékenység: User list gombra kattintás<br>
Elvárt eredmény: Userek listázása listboxban<br>
Valós eredmény: Userek listázása listboxban<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:32

Tevékenység: User kijelölése listboxban, Modify gombra kattintás<br>
Elvárt eredmény: User űrlap megjelenítése kitöltve a user adataival<br>
Valós eredmény: User űrlap megjelenítése kitöltve a user adataival<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:32

Tevékenység: User módosításakor email cím kitörlése, Modify user gombra kattintás<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Something went wrong. Please try again” felirat megjelenítése<br>
Megfelelő?: igen<br>
Komment: A hibaüzenet nem írja le, hogy mi a probléma<br>
Időpont 2023.04.29. 16:34

Tevékenység: User módosításakor admin box kipipálása, Modify user gombra kattintás<br>
Elvárt eredmény: Megerősítés kérése<br>
Valós eredmény: “Are you sure you want this user to be an admin?” ablak megjelenítése, “No” gombra kattintva “User succesfully modified” ablak megjelenítése, userek megjelenítése listboxban, a user admin tulajdonsága továbbra is false<br>
Megfelelő?: igen<br>
Komment: az ablak által megjelenített üzenet ellenére a felhasználó továbbra sem admin, az üzenet nem elég pontos<br>
Időpont 2023.04.29. 16:35

Tevékenység: User módosításakor admin box kipipálása, Modify user gombra kattintás<br>
Elvárt eredmény: Megerősítés kérése<br>
Valós eredmény: “Are you sure you want this user to be an admin?” ablak megjelenítése, “Yes” gombra kattintva “User succesfully modified” ablak megjelenítése, userek megjelenítése listboxban, a user admin tulajdonsága true-ra változott<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:37

Tevékenység: Modify user űrlapon Cancel gombra kattintás<br>
Elvárt eredmény: Kezdőképernyő megjelenítése<br>
Valós eredmény: Kezdőképernyő megjelenítése<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:37

Tevékenység: Item list gombra kattintás<br>
Elvárt eredmény: Itemek listázása listboxban<br>
Valós eredmény: Itemek listázása listboxban<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:39

Tevékenység: Item kijelölése listboxban, Modify gombra kattintás<br>
Elvárt eredmény: Item űrlap megjelenítése kitöltve az item adataival<br>
Valós eredmény: Item űrlap megjelenítése kitöltve az item adataival<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:40

Tevékenység: New item gombra kattintás<br>
Elvárt eredmény: Üres Item űrlap megjelenítése<br>
Valós eredmény: Üres Item űrlap megjelenítése<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:40

Tevékenység: Add item gombra kattintás üres űrlapon<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please add the name of the item” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:42

Tevékenység: Add item gombra kattintás egy már létező item névvel az űrlapon<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please adda a unique item name, an item with this name already exists in the database” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:43

Tevékenység: Add item gombra kattintás statisztikák kiválasztása nélkül<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please choose all three statistics” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:44

Tevékenység: Add item gombra kattintás két ugyanolyan statisztika kiválasztásával<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please choose three different statistics” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:44

Tevékenység: Add item gombra kattintás statisztika mennyiség megadása nélkül<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please add numeric value to stat {1/2/3} amount” hibaüzenet(ek) megjelenítése, több esetén egymás után, {1/2/3} a kitöltetlen statisztika száma<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:46

Tevékenység: Add item gombra kattintás statisztika mennyiségnek (számmá nem átalakítható) string érték megadása után<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please add numeric value to stat {1/2/3} amount” hibaüzenet(ek) megjelenítése, több esetén egymás után, {1/2/3} a hibásan kitöltött statisztika száma<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet
Időpont 2023.04.29. 16:47

Tevékenység: Add item gombra kattintás slot kiválasztása nélkül<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please choose a slot” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:49

Tevékenység: Add item gombra kattintás material kiválasztása nélkül<br>
Elvárt eredmény: Hibaüzenet megjelenítése<br>
Valós eredmény: “Please choose a material” hibaüzenet megjelenítése<br>
Megfelelő?: igen<br>
Komment: részletes hibaüzenet<br>
Időpont 2023.04.29. 16:51

Tevékenység: Add item gombra kattintás helyesen megadott adatokkal<br>
Elvárt eredmény: Item felvétele az adatbázisba<br>
Valós eredmény: “Item added” üzenet, itemek megjelenítése listboxban a megadott itemmel együtt, tehát az item felvétele az adatbázisba megtörtént<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:52

Tevékenység: Item kijelölése és a Delete gombra kattintás<br>
Elvárt eredmény: Megerősítés után item törlése<br>
Valós eredmény: “Are you sure?” ablak megjelenítése, “No” gombra kattintva eltűnik, “Yes” gombra kattintva “Item #{item} deleted” ablak megjelenítése, {item} az item id-ja, majd a userek listázása listboxban<br>
Megfelelő?: igen<br>
Komment: a kezdőképernyő helyett a userek listájára irányít a program itemek törlése során is.<br>
Időpont 2023.04.29. 16:53

Tevékenység: Exit gombra kattintás<br>
Elvárt eredmény: Megerősítés kérése után a program bezárása<br>
Valós eredmény: “Are you sure?” ablak megjelenítése, “No” gombra kattintva eltűnik, “Yes” gombra kattintva a program bezárul<br>
Megfelelő?: igen<br>
Időpont 2023.04.29. 16:55