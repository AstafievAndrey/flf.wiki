Создать объект SxGeo<br>
$SxGeo = new SxGeo(); <br>
Определяем страну c БД содержащими страны (SxGeo Country)<br>
$country = $SxGeo->getCountry($ip);  (возвращает двухзначный ISO-код страны)<br>
// $SxGeo->getCountryId($ip); (возвращает номер страны)<br>
Определяем город (SxGeo City, GeoLite City, IpGeoBase)<br>
// $SxGeo->getCity($ip); (возвращает с краткой информацией, без названия региона и временной зоны)<br>
// $SxGeo->getCityFull($ip); (возвращает полную информацию о городе и регионе)<br>
$city = $SxGeo->get($ip); (выполняет getCountry либо getCity в зависимости от типа базы)<br>
