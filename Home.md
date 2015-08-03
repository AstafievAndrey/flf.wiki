Создать объект SxGeo
$SxGeo = new SxGeo(); 
Определяем страну c БД содержащими страны (SxGeo Country)
$country = $SxGeo->getCountry($ip);  (возвращает двухзначный ISO-код страны)
// $SxGeo->getCountryId($ip); (возвращает номер страны)
Определяем город (SxGeo City, GeoLite City, IpGeoBase)
// $SxGeo->getCity($ip); (возвращает с краткой информацией, без названия региона и временной зоны)
// $SxGeo->getCityFull($ip); (возвращает полную информацию о городе и регионе)
$city = $SxGeo->get($ip); (выполняет getCountry либо getCity в зависимости от типа базы)
