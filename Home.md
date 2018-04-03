**Сataclysm DDA** — это уникальный рогалик, включающий в себя нестандартный сеттинг, полностью открытый мир, широкие системы крафта, строительства и конструирования автомобилей.

**ВСЕ ИМЕЮЩИЕСЯ СТРАНИЦЫ ДОСТУПНЫ СПРАВА, В БЛОКЕ "PAGES" ————>**

# Официальные ссылки:
* [Официальный сайт](http://ru.cataclysmdda.com/)
* [Официальный форум](https://discourse.cataclysmdda.org/)
* [Английская вики](http://cddawiki.chezzo.com/cdda_wiki/index.php?title=Main_Page)
* [Списки предметов](http://cdda-trunk.chezzo.com/) и их описания,рецепты крафта (англ.)
* [Гитхаб](https://github.com/CleverRaven/Cataclysm-DDA) катаклизма, баги и предложения следует писать в [Issues](https://github.com/CleverRaven/Cataclysm-DDA/issues)
* [Чейнджлоги](http://ci.narc.ro/job/Cataclysm-Matrix/changes) на английском
* [Онлайн каталог всех вещей в кате](http://cdda-trunk.estilofusion.com/)
* [Лор по игре на русском (спойлеры)](https://github.com/shapkees/CataThread/wiki/3.-%D0%9B%D0%BE%D1%80-%D0%B8%D0%B3%D1%80%D1%8B)
* [Тема на офф форуме, с ссылками на все более или менее поддерживаемые моды](https://discourse.cataclysmdda.org/c/game-talk/the-lab)

# Ссылки треда:
* Сохраненные [треды](https://yadi.sk/d/GdQYFjkx3JkJUh) 2.33 Гб
* Группа каты во [втентаклях](https://vk.com/evac_shelter) - на случай если тред утонул/долго не отвечают в треде
* Конфа в [телеге](http://t.me/catadda/)

# F.A.Q.

#### Где скачать?
Качаем последнюю ссылку [здесь](http://dev.narc.ro/cataclysm/jenkins-latest/) 

Есть и другие ненужные сборки:
* **Curses/console** — не поддерживают графику и звуки, *медленнее* работают.
* **Стабильные релизы** — в них вы не натолкнётесь на фатальные баги, но при этом они представляют из себя говно мамонта без множества фич экспериментальных релизов.

Рекомендую использовать [лаунчер](https://github.com/remyroy/CDDA-Game-Launcher/releases). Сам скачает последний билд, сделает бекап версии, накатит музон моды и т.д.

Отдельные версии для мобильных устройств: [Android](https://play.google.com/store/apps/details?id=com.MichaelDavies.CataclysmDDA&hl=ru), [iOS](https://itunes.apple.com/us/app/cataclysm-dark-days-ahead/id1017236109?mt=8).

#### А русек есть?
Есть, вшит в игру. Изначально игра на том же языке, что и система. Можно изменить в настройках.

#### А у меня вместо букв квадраты/ничего нет.
Качаем шрифт [отсюда](https://yadi.sk/d/pCaRlyhl3SyWoX) рекомендуемый шрифт или [этот](http://files.ax86.net/terminus-ttf/files/4.39/) шрифт и кидаем его в папку `data/font`.
<details> 
  <summary>Если не помогло, читаем </summary>
   Oткрываем файл fonts.json в папке config, которая появится после первого запуска и заменяем весь текст на следующий:

```
{
"fontblending" : false,
"fontwidth" : 8,
"fontheight" : 16,
"fontsize" : 16,
"typeface" : "TerminusTTF-4.39",
"map_fontwidth" : 8,
"map_fontheight" : 16,
"map_fontsize" : 16,
"map_typeface" : "TerminusTTF-4.39",
"overmap_fontwidth" : 8,
"overmap_fontheight" : 16,
"overmap_fontsize" : 16,
"overmap_typeface" : "TerminusTTF-4.39"
}
``` 
</details>

#### А можно поставить другой шрифт? 

Можно, для этого нужно закинуть шрифт в папку data/font и указать его имя (без расширения) в config/fonts.json. 

Можно установить разные шрифты: 
* typeface — меню и сообщения 
* map_typeface — игровой экран (если тайлы отключены)
* overmap_typeface — глобальная карта. Но так как версия под виндовс не умеет в антиалиасинг, шрифты, кроме точечных, будут выглядеть как говно.

#### Как переключить вкладку на экране создания мира/персонажа?
`>`
#### Как переключить вкладку на экране выбора модов
`Tab`

#### Которой кнопкой сделать действие нейм?
Нажать `Esc`, далее выбрать `Keybindings` и найти нужный хоткей, заодно можно увидеть множество полезных действий.

#### А как...?
Нажимаем Esc/помощь или `?`. Справка объяснит, как переключаться между экранчиками и управление, если вызвать её уже в игре. К тому же там есть внутриигровое руководство, рекомендуемое к прочтению. Если ты вообще никогда не играл в рогалики, стоит пройти обучение.
**ОТКРОЙ МЕНЮ СПРАВКИ ПИДОР НЕОБУЧАЕМЫЙ — ИЗУЧИ ГОРЯЧИЕ КЛАВИШИ, БЛЯТЬ!**

#### А графон?
Есть [несколько](https://github.com/shapkees/CataThread/wiki/%D0%A2%D0%B0%D0%B9%D0%BB%D1%81%D0%B5%D1%82%D1%8B) тайлсетов, они показаны на оп-пике треда. Остальные устарели.

#### А звук, музон? 
Саундпаки:
* [ChestHole](http://chezzo.com/cdda/ChestHoleSoundSet.zip) — для последних эксперименталок, копируется в data\sound папкой целиком и подключается в настройках
* [2ch soundpack](https://drive.google.com/drive/folders/1rBW7kuJIonKOTSB4FPaF3WOfuKqP7D60) — саундпак от местного анона
* [Catasounds](http://chezzo.com/cdda/catasounds.zip) — для стабилки и не последних эксперименталок. Его просто скопировать в data\sound с заменой файлов