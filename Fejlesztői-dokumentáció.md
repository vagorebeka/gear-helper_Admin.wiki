A programon belül létező függvények listája.

        /// <summary>
        /// Az itemek neveit rendezi egy listába.
        /// </summary>
        /// <returns>Lista, tagjai: minden item neve.</returns>
        private List<String> itemNamesToList()

        /// <summary>
        /// Létrehoz egy listboxot listázáshoz.
        /// </summary>
        private void addListBox()

        /// <summary>
        /// Létrehoz egy "Cancel" feliratú gombot.
        /// </summary>
        private void addCancelButton()

        /// <summary>
        /// Kitörli a stackPanel tartalmát.
        /// </summary>
        /// <param name="sender">cancelButton</param>
        /// <param name="e"></param>
        private void CancelButton_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Hibaüzenet arra az esetre, amikor kijelölés nélkül próbál a felhasználó módosítani vagy törölni.
        /// </summary>
        private void nothingSelected()

        /// <summary>
        /// Általános hibaüzenet.
        /// </summary>
        private void somethingWentWrong()

        /// <summary>
        /// Megerősítést kér a felhasználótól. "Yes" válasz esetén a program bezáródik.
        /// </summary>
        /// <param name="sender">exitButton</param>
        /// <param name="e"></param>
        private void exitButton_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Hozzáadja a ComboBoxokhoz azoknak tartalmát az Add item és Modify item űrlapok megnyitásakor.
        /// </summary>
        private void comboBoxAddItems()

        /// <summary>
        /// Kitörli az Add item és Modify item űrlapok tartalmát.
        /// </summary>
        private void clearItemForm()

        /// <summary>
        /// Formázva kilistázza az itemek adatait.
        /// </summary>
        private void listItems()

        /// <summary>
        /// Formázva kilistázza a felhasználók adatait.
        /// </summary>
        private void listUsers()

        /// <summary>
        /// Létrehozza a New item űrlapot.
        /// </summary>
        /// <param name="sender">newItem</param>
        /// <param name="e"></param>
        private void newItem_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Leellenőrzi a megadott adatokat és elküldi az új item adatait a kliensnek POST requesttel.
        /// </summary>
        /// <param name="sender">addItem</param>
        /// <param name="e"></param>
        private async void addItem_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Ellenőrzi, hogy mindhárom statisztika ki van választva és nincs két egyező választás.
        /// </summary>
        /// <returns>A statisztika helyesen lett-e megadva.</returns>
        private bool statChoiceTry()

        /// <summary>
        /// Ellenőrzi, hogy a statisztika mennyisége meg lett adva mindhárom helyen és szám lett megadva.
        /// </summary>
        /// <returns>A statisztika mennyisége helyesen lett-e megadva.</returns>
        private bool statAmountsTry()

        /// <summary>
        /// Ellenőrzi, hogy lett név megadva, és a megadott név nem szerepel még a nevek listájában.
        /// </summary>
        /// <returns>A név helyesen lett-e megadva.</returns>
        private bool nameTry()

        /// <summary>
        /// Ellenőrzi, hogy lett-e slot kiválasztva.
        /// </summary>
        /// <returns>Van-e kiválasztott slot.</returns>
        private bool slotTry()

        /// <summary>
        /// Ellenőrzi, hogy lett-e material kiválasztva.
        /// </summary>
        /// <returns>Van-e kiválasztott material.</returns>
        private bool materialTry()

        /// <summary>
        /// Átalakítja a ComboBoxban megadott materialt számmá, hogy ezt az adatot lehessen továbbküldeni az adatbázisnak.
        /// </summary>
        /// <returns>A kiválasztott materialnak megfelelő szám.</returns>
        private int materialConvert()

        /// <summary>
        /// A listBoxban kiválasztott elem alapján eldönti, hogy item vagy user van kiválasztva, illetve hogy van-e kiválasztás.
        /// </summary>
        /// <param name="sender">modifyBtn</param>
        /// <param name="e"></param>
        private void modifytBtn_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Létrehozza a Modify item űrlapot és kitölti a módosítandó item adataival.
        /// </summary>
        private void modifyItem()

        /// <summary>
        /// Leellenőrzi a megadott adatokat és elküldi a módosított item adatait a kliensnek PUT requesttel.
        /// </summary>
        /// <param name="sender">ModifyItem</param>
        /// <param name="e"></param>
        private async void ModifyItem_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Létrehozza a Modify user űrlapot és kitölti a módosítandó user adataival.
        /// </summary>
        private void modifyUser()

        /// <summary>
        /// Leellenőrzi a megadott adatokat és elküldi a módosított user adatait a kliensnek PUT requesttel.
        /// </summary>
        /// <param name="sender">ModifyUser</param>
        /// <param name="e"></param>
        private async void ModifyUser_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Átalakítja az adatbázisban tárolt material számot az annak megfelelő stringgé.
        /// </summary>
        /// <param name="itemToModify">A Modify item űrlapon lévő item.</param>
        /// <returns>Az item material tulajdonsága stringként.</returns>
        private String convertMaterialBack(Item itemToModify)

        /// <summary>
        /// Ellenőrzi, hogy a felhasználó nem saját magát próbálja kitörölni, majd megerősítést kér a felhasználótól, és "Yes" válasz esetén meghívja a delete() metódust.
        /// </summary>
        /// <param name="sender">deleteBtn</param>
        /// <param name="e"></param>
        private void deleteBtn_Click(object sender, RoutedEventArgs e)

        /// <summary>
        /// Ellenőrzi, hogy item vagy user lett kijelölve, majd a megfelelő objektumot DELETE requesttel kitörli és erről megerősítést mutat.
        /// </summary>
        /// <param name="o">A listBoxban kiválasztott elem.</param>
        private async void delete(object o)