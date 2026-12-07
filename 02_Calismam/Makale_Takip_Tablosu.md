```dataview
TABLE 
  Makale-Adı AS "Makale",
  Yazar(lar) AS "Yazarlar",
  Yayım-Tarihi AS "Yıl",
  Ana-Konusu AS "Konu",
  Makale-Okunup-İncelendi-mi AS "İncelendi"
FROM "01_Makaleler"
SORT file.ctime DESC
```
