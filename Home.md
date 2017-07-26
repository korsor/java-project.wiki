10 ประเทศที่มีประชากรมากที่สุดในโลก
```
SELECT Name,Population
FROM `country`
ORDER BY `Population` 
DESC LIMIT 10
```

10 ประเทศที่มีอายุประชากรเฉลี่ยมากที่สุดในเอเชีย
```
SELECT Name,LifeExpectancy 
FROM `country` 
WHERE Continent = 'asia'
ORDER BY `LifeExpectancy` 
DESC LIMIT 10
```
