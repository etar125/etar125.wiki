**Exodos** - игра, чем-то похожая на Lambda Wars, в котором придётся делать свой "город", нападать на захватчиков или просто защищаться.<br>
Изначально это должен был быть простой платформер:<br>
![exodoswall](https://user-images.githubusercontent.com/116297277/235352077-bc00c137-7007-430a-863a-0ca31967e547.png)
![exodosbg](https://user-images.githubusercontent.com/116297277/235352082-c5f1d3c0-8d8a-4d3c-a410-7c58e5ad57dd.png)
![exodosd](https://user-images.githubusercontent.com/116297277/235352086-cdd95a1e-6d00-41b2-a095-7225d426748b.png)
![exodoskey](https://user-images.githubusercontent.com/116297277/235352136-298b6ab1-9be9-491d-8947-fcacf8329387.png)<br>
![exodoslogo](https://user-images.githubusercontent.com/116297277/235352091-ec5054cb-c4d3-4ac3-9070-d8f42760a773.png)<br>
Однако, по [Очень Значимой Причине](https://ru.wikipedia.org/wiki/%D0%9B%D0%B5%D0%BD%D1%8C), разработка приостановилась. И я решил сделать Lambda Wars на минималках. ХЗ смогу ли. Наверное смогу, т.к. ну как бы да. Хотя, если будет [Очень Значимая Причина](https://ru.wikipedia.org/wiki/%D0%9B%D0%B5%D0%BD%D1%8C)... (Ну блин, сорян. Тут просто стооооооолько интересных манг)<br>
Ладно. Вот ещё записи:<br>
1 житель - 0 боевой мощи, 1 население, 1 HP<br>
1 разведчик - 1 боевая мощь, 1 население, 5 HP   (используется для открытия базы для дальнейших действий)<br>
1 новобранец - 2 боевая мощи, 1 население, 10 HP<br>
1 солдат - 5 боевой мощи, 2 населения, 20 HP<br>
1 ветеран - 20 боевой мощи, 5 населения, 50 HP   (доступен только после двух "войн")<br>
HP = HP базы<br>
Все солдаты собираются в одного и атакуют выбранную постройку врага.<br>
Можно сделать несколько таких солдат.<br>
Текстуры:<br>
![enemyvillager](https://user-images.githubusercontent.com/116297277/235353095-a9ab36db-cdc8-473b-84a1-22cae51848bb.png)
![enemyspy](https://user-images.githubusercontent.com/116297277/235353085-62910456-2af3-48b6-8863-3678d3285894.png)
![enemysoldier](https://user-images.githubusercontent.com/116297277/235353076-be044da8-58e3-4d7a-a950-f1b3fd2b4d3c.png)
![enemyveteran](https://user-images.githubusercontent.com/116297277/235353089-9f3c2e18-f682-4bb7-b497-645c9908d9c8.png)
![ourvillager](https://user-images.githubusercontent.com/116297277/235353125-428cb150-ce1f-47ed-9428-25e23dbe6f84.png)
![ourspy](https://user-images.githubusercontent.com/116297277/235353109-35859d01-4793-40e9-ae88-92a377aedae6.png)
![oursoldier](https://user-images.githubusercontent.com/116297277/235353107-3a4d2c67-7e68-4452-a0ca-666694aa1304.png)
![ourveteran](https://user-images.githubusercontent.com/116297277/235353115-3a7e22fe-b466-47ee-a0dc-9731603a1ef0.png)
![exodosfloor](https://user-images.githubusercontent.com/116297277/235353129-40e6cdd9-be5d-4faf-b3ce-f15dbf408f14.jpg)<br>
Немного подумал, и вот вам постройки:
Штаб - основная постройка, без неё - поражение.
Шахта - источник металла.
Электростанция - источник энергии.
Казарма - источник солдат.
Дом - источник жителей.
Для создания ЛЮБОГО солдата требуется 1 житель.
Макс население - 100(как и в лямбде)
В первых версиях никаких нападений не будет. Да и других "городов" тоже. Наверное. А всё из-за того, что надо думать как сделать... А нет. Не надо. Но всё равно, нападений не будет.

[ Add a custom f](https://github.com/etar125/etar125/wiki/_new?wiki%5Bname%5D=_Footer)
