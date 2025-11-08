Qun 1. Show the total population of the world.

SELECT SUM(population) FROM world;

Qun 2. List all the continents - just once each.

select distinct continent from world

Qun 3. Give the total GDP of Africa

select sum(gdp) from world where continent = 'Africa'

Qun 4. How many countries have an area of at least 1000000

select count(name) from world where area > 1000000

Qun 5. What is the total population of ('Estonia', 'Latvia', 'Lithuania')

select sum(population) from world where name = 'Estonia' or name = 'Latvia' or name = 'Lithuania';

Qun 6. For each continent show the continent and number of countries.

select continent, count(name) from world group by continent

Qun 7. For each continent show the continent and number of countries with populations of at least 10 million.

SELECT continent, COUNT(name) 
FROM world
WHERE population >= 10000000
GROUP BY continent;

qun 8. List the continents that have a total population of at least 100 million.

SELECT continent
FROM world
GROUP BY continent
HAVING SUM(population) >= 100000000;
