# Modellek

## Profile
Alapértelmezett django user kiegészítése saját mezőinkkel.

## GameGroup
Azonos típusó játékokat foglalja magában. Ennek a neve, leírása, értékelése, stb. látszódik a kölcsönzéseknél.

## GamePiece
* Maga a fizikai játék. Itt kezeljük, hogy ki van-e adva, kinél van, stb. Ha van 2 pakli solo kártyánk, akkor az 2 GamePiece, ami ugyan ahhoz a GameGroup-hoz tartozik.
* Ennek a `notes` mezője a több ugyanazon játék közüli ismertető jegyét tárolja.
* Lehet tulajdonosa, ha null akkor a kör az (körnek akár lehetne valami dummy user is).

## GamePack
Egy játékcsomag, pl. táborra, nyugis baráti társaságoknak, stb. ajánlott.

## InventoryItem
Egy leltározás eredménye egy adott játékról (hiányzik-e abból a játékból, játszható-e, stb.)

## Rent
Egy kölcsönzést reprezentál. Hozzá tartoznak játékok, kölcsönző, kommentek.

## RentAction
Egy kölcsönzéshez tartozó feladat: elfogadás, kiadás, stb.

## Comment
Egy kölcsönzéshez tartozó kommentek.