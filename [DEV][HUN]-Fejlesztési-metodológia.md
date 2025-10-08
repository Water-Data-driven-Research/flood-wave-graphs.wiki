# Project issue-k kezelése
- Ha egy issue készen áll az átnézésre, kommentben megjelölni az átnézésért felelős assignee-t és mehet az "in review"-ba

# Implementációs diagram
- diagram létrehozása (osztályok, függvények, adatstruktúrák, kommunikáció)
- Wiki oldal létrehozása a diagram elmagyarázásához és egyéb design döntésekhez
- az algoritmushoz szükséges paraméterek tárolásának módja, formátuma, adatstruktúra felépítése (példa, ha bonyolult)
- az algoritmusban leimplementált képletek, formulák felvitele a Wiki-re

# Implementáció
- branch megnyitása (ha nincs)
  - nevezéktan: `dev/<branch-name>` (a branch neve `-`-ekkel legyen elválasztva)
- branch linkelése az issue-hoz (Development)
- implementáció: funkcionalitás, docstring-ek
- PR létrehozása az implementáció kezdetén
- meglévő implementációs diagram adaptálása (ha szükséges) -> a wiki-ben ezt az issue-t is fel kell tüntetni!
- Github Action létrehozása az implementáció tesztelésére (összekötés a PR-tel)
- előkészítés code review-ra

# Pull Request review
A PR review nem egykörös review: iteratív módon történik, a változtatásokat mindig mindenkinek ellenőriznie kell (ha már valaki elfogadta a PR-t, az is).
A PR review során az alábbiakat kell ellenőrizni:
- implementációs diagram összhangban van a kóddal 
- docstring-ek elérhetőek, olvashatóak, érthetőek
- metódusok, változók neve értelmezhető
- ha egy metódus túl sok sornyi logikát tartalmaz, akkor javaslatot tenni refaktorálásra
- minden osztálynak, metódusnak EGY felelősségi köre van (Single Responsibility Principle)
- az implementáció átmegy a teszten

A review-hoz a Github-on létrehozott PR-nál a kódsorokat átnézve lehet
- adott kódsorhoz/blokkhoz kommentet tenni
- általános (globális) kommenteket lehet tenni

A kódoló utolsó feladatai:
- implementáció közbeni design döntések dokumentálása (ha az implementációs diagram nem tartalmazza még)