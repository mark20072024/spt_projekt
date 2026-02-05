SPT projekt

1. beállításénak menete
Root Bridge kiválasztása
Az a switch lesz a root, amelynek a Bridge ID-je a legkisebb
Bridge ID = prioritás + MAC-cím
Root Port kiválasztása
Minden nem root switch kiválasztja azt a portot,
amelyen a legkisebb költséggel éri el a root bridge-et
Designated Portok kijelölése
Minden hálózati szegmensben egy aktív port maradhat
Portok állapotba kerülnek
Forwarding (adatforgalom)
Blocking (lezárva, hogy ne legyen hurok)
Állapotváltási folyamat
Blocking → Listening → Learning → Forwarding
(ez időigényes!)

2. előnyei

Megakadályozza a hálózati hurkokat
Elkerüli a broadcast stormot
Automatikusan újraszervezi a hálózatot hiba esetén
Növeli a hálózat stabilitását

3. hátrányai

Lassú konvergencia
Egy port aktiválása akár 30–50 másodperc
Nem használja ki az összes linket
A redundáns kapcsolatok közül mindig van, ami blokkolva van
Nagy hálózatban bonyolultabb
Rossz prioritás → nem ideális root bridge
Emiatt születtek gyorsabb verziók:
RSTP (Rapid STP)
MSTP

4. gyakorlati példák

Irodai hálózat
Több switch redundáns kábelekkel
STP blokkol egy útvonalat → nincs hurok
Két switch dupla összeköttetéssel
2 kábel megy köztük
STP az egyiket blocking állapotba teszi
Hiba esetén
Aktív link megszakad
STP aktiválja a korábban blokkolt portot
Szervertermek
Redundancia kötelező
STP biztosítja, hogy mindig csak egy aktív út legyen
