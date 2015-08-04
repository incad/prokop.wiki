# Datové zdroje #

Datový zdroj pro sklízení záznamů je definován jako jeden záznam v entitě [Zdroj](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Zdroj.java). Vlastní výkonný kód zdroje je definován názvem spustitelné třídy v poli `trida`, této třídě jsou předány parametry z pole `parametry`. Určená spustitelná třída sklízí záznamy z fyzického datového zdroje (např. pomocí OAI-PMH), pomocí interního API systému Prokop je ukládá jako záznamy do entity [Zaznam](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Zaznam.java) (a jejích podřízených opakovaných polí). Celkový výsledek průběhu jedné sklizně je nakonec zapsán do entity [Sklizen](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Sklizen.java).

# Analytické moduly #

Analytický modul je definován záznamem v entitě [Modul](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Modul.java). Vlastní výkonný kód modulu je definován názvem spustitelné třídy v poli `trida`, této třídě jsou předány parametry z pole `parametry`. Spustitelná třída analyzuje záznamy v entitě [Zaznam](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Zaznam.java) a celkový výsledek analýzy uloží jako zaznam v entitě [Analyza](http://code.google.com/p/prokop/source/browse/trunk/src/cz/incad/prokop/server/data/Analyza.java).

Seznam existujících analytických modulů je na stránce [Analytické moduly](AnalytickeModuly).
