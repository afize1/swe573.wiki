# WikiData
WikiData is a project that contains edited informations from wikipedia and wikimedia commons, and the other wikis. It can be reached by everyone with free, and it supports multi-language. Moreover, anyone can add new informations or edit the existing, thus it can be said that it is collaborative.

WikiData storage consist of items and each item contains label, definition and lots of nicknames. Also, each item have Douglas Adams prefix and numbers which is unique code of the item. Moreover, items include characteristics with property name and value.

WikiData has lots of tools for users to use it easily. For example, users can search willed data via query data tool (example is given in the below). Moreover, it provides API services to search and get data from wiki databases. Details about the api is given [here](https://www.mediawiki.org/wiki/Wikibase/API).

[Query service example](https://query.wikidata.org/#%23Resimleriyle%20kediler%0A%23defaultView%3AImageGrid%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Fpic%0AWHERE%0A%7B%0A%3Fitem%20wdt%3AP31%20wd%3AQ146%20.%0A%3Fitem%20wdt%3AP18%20%3Fpic%0ASERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22%20%7D%0A%7D):
SELECT ?item ?itemLabel ?pic
WHERE
{
?item wdt:P31 wd:Q146 .
?item wdt:P18 ?pic
SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en" }
}