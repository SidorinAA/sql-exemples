# sql-exemples

## Q1:
```sql
WITH beatles_releases AS (
    SELECT 
        r.id,
        r.name AS release_name,
        MIN(ri.date_year) AS release_year
    FROM release r
    JOIN artist_credit ac ON r.artist_credit = ac.id
    JOIN artist_credit_name acn ON ac.id = acn.artist_credit
    JOIN artist a ON acn.artist = a.id
    JOIN release_info ri ON r.id = ri.release
    JOIN area ar ON ri.area = ar.id
    WHERE a.name = 'The Beatles'
    AND ar.name = 'United Kingdom'
    GROUP BY r.id, r.name
),
uk_vinyl_releases AS (
    SELECT 
        br.release_name,
        br.release_year,
        br.id
    FROM beatles_releases br
    JOIN medium m ON br.id = m.release
    JOIN medium_format mf ON m.format = mf.id
    WHERE mf.name = '12" Vinyl'
    AND br.release_year < 1970
    AND br.release_year IS NOT NULL
)
SELECT 
    release_name,
    MIN(release_year) AS release_year
FROM uk_vinyl_releases
GROUP BY release_name
ORDER BY release_year, release_name;
```
| RELEASE_NAME | RELEASE_YEAR |
|--------------|--------------|
| Please Please Me | 1963 |
| With The Beatles | 1963 |
| A Hard Day's Night | 1964 |
| Beatles for Sale | 1964 |
| Help! | 1965 |
| Rubber Soul | 1965 |
| A Collection of Beatles Oldies | 1966 |
| Revolver | 1966 |
| Magical Mystery Tour | 1967 |
| Sgt. Pepper's Lonely Hearts Club Band | 1967 |
| The Beatles' First | 1967 |
| The Beatles | 1968 |
| Abbey Road | 1969 |



## Q2:
```sql
SELECT 
    r.name AS release_name,
    ac.name AS artist_name,
    ri.date_year AS release_year
FROM release r
JOIN artist_credit ac ON r.artist_credit = ac.id
JOIN medium m ON r.id = m.release
JOIN medium_format mf ON m.format = mf.id
JOIN release_info ri ON r.id = ri.release
WHERE mf.name = 'Cassette'
    AND ri.date_year IS NOT NULL
    AND ri.date_month IS NOT NULL
    AND ri.date_day IS NOT NULL
ORDER BY 
    ri.date_year DESC,
    ri.date_month DESC,
    ri.date_day DESC,
    r.name ASC,
    ac.name ASC
LIMIT 10;
```
| release_name | artist_name | release_year |
|--------------|-------------|--------------|
| Lesions of a Different Kind | Undeath | 2020 |
| Heaven & Hell | Ava Max | 2020 |
| Termination Shock | Traveler | 2020 |
| Women in Music, Pt. III | HAIM | 2020 |
| Flashback | Haunt | 2020 |
| Moonth | Merce Lemon | 2020 |
| PUNANI | 6ix9ine | 2020 |
| Deep Dyed | Deep Dyed | 2020 |
| Meurtrières | Meurtrières | 2020 |
| Moondog Vol.1 | Dan Peters | 2020 |


## Q3:
```sql
WITH artist_releases AS (
    SELECT 
        a.name AS artist_name,
        ri.date_month,
        COUNT(*) AS release_count
    FROM artist a
    JOIN artist_credit_name acn ON a.id = acn.artist
    JOIN artist_credit ac ON acn.artist_credit = ac.id
    JOIN release r ON ac.id = r.artist_credit
    JOIN release_info ri ON r.id = ri.release
    WHERE a.type = 1 -- Person
        AND a.name LIKE 'Elvis%'
        AND ri.date_month IS NOT NULL
    GROUP BY a.name, ri.date_month
),
ranked_months AS (
    SELECT 
        artist_name,
        date_month,
        release_count,
        ROW_NUMBER() OVER (
            PARTITION BY artist_name 
            ORDER BY release_count DESC, date_month ASC
        ) AS month_rank
    FROM artist_releases
)
SELECT 
    artist_name,
    date_month,
    release_count
FROM ranked_months
WHERE month_rank = 1
ORDER BY release_count DESC, artist_name ASC;
```
| artist_name | date_month | release_count |
|-------------|--------:|--------:|
| Elvis Presley | 10 | 57 |
| Elvis Costello | 9 | 21 |
| Elvis Crespo | 4 | 9 |
| Elvis Depressedly | 10 | 3 |
| Elvis Nick | 9 | 2 |
| Elvis Perkins | 2 | 2 |
| Elvis Blue | 9 | 1 |
| Elvis Magno | 2 | 1 |
| Elvis Martínez | 5 | 1 |
| Elvis McFly | 10 | 1 |

## Q4:
```sql
WITH decade_stats AS (
    SELECT 
        CASE 
            WHEN begin_date_year BETWEEN 1900 AND 1909 THEN '1900s'
            WHEN begin_date_year BETWEEN 1910 AND 1919 THEN '1910s'
            WHEN begin_date_year BETWEEN 1920 AND 1929 THEN '1920s'
            WHEN begin_date_year BETWEEN 1930 AND 1939 THEN '1930s'
            WHEN begin_date_year BETWEEN 1940 AND 1949 THEN '1940s'
            WHEN begin_date_year BETWEEN 1950 AND 1959 THEN '1950s'
            WHEN begin_date_year BETWEEN 1960 AND 1969 THEN '1960s'
            WHEN begin_date_year BETWEEN 1970 AND 1979 THEN '1970s'
            WHEN begin_date_year BETWEEN 1980 AND 1989 THEN '1980s'
            WHEN begin_date_year BETWEEN 1990 AND 1999 THEN '1990s'
            WHEN begin_date_year BETWEEN 2000 AND 2009 THEN '2000s'
            WHEN begin_date_year BETWEEN 2010 AND 2019 THEN '2010s'
            WHEN begin_date_year BETWEEN 2020 AND 2023 THEN '2020s'
        END AS decade,
        COUNT(*) AS num_artist_group
    FROM artist a
    JOIN area ar ON a.area = ar.id
    WHERE a.type = 2 -- Group
        AND ar.name = 'United States'
        AND a.begin_date_year BETWEEN 1900 AND 2023
        AND a.begin_date_year IS NOT NULL
    GROUP BY 
        CASE 
            WHEN begin_date_year BETWEEN 1900 AND 1909 THEN '1900s'
            WHEN begin_date_year BETWEEN 1910 AND 1919 THEN '1910s'
            WHEN begin_date_year BETWEEN 1920 AND 1929 THEN '1920s'
            WHEN begin_date_year BETWEEN 1930 AND 1939 THEN '1930s'
            WHEN begin_date_year BETWEEN 1940 AND 1949 THEN '1940s'
            WHEN begin_date_year BETWEEN 1950 AND 1959 THEN '1950s'
            WHEN begin_date_year BETWEEN 1960 AND 1969 THEN '1960s'
            WHEN begin_date_year BETWEEN 1970 AND 1979 THEN '1970s'
            WHEN begin_date_year BETWEEN 1980 AND 1989 THEN '1980s'
            WHEN begin_date_year BETWEEN 1990 AND 1999 THEN '1990s'
            WHEN begin_date_year BETWEEN 2000 AND 2009 THEN '2000s'
            WHEN begin_date_year BETWEEN 2010 AND 2019 THEN '2010s'
            WHEN begin_date_year BETWEEN 2020 AND 2023 THEN '2020s'
        END
)
SELECT 
    decade,
    num_artist_group
FROM decade_stats
WHERE decade IS NOT NULL
ORDER BY decade;
```
| decade | num_artist_group |
|--------|-----------------:|
| 1900s | 6 |
| 1910s | 15 |
| 1920s | 63 |
| 1930s | 69 |
| 1940s | 102 |
| 1950s | 356 |
| 1960s | 1304 |
| 1970s | 989 |
| 1980s | 2215 |
| 1990s | 4545 |
| 2000s | 5788 |
| 2010s | 2547 |
| 2020s | 18 |

## Q5:
```sql
WITH artist_aliases AS (
    SELECT 
        a.name AS artist_name,
        aa.name AS alias_name,
        LOWER(aa.name) AS alias_lower
    FROM artist a
    JOIN artist_alias aa ON a.id = aa.artist
    WHERE a.name LIKE '%John'
        AND a.id IN (
            SELECT artist 
            FROM artist_alias 
            GROUP BY artist
        )
),
filtered_aliases AS (
    SELECT 
        artist_name,
        alias_name
    FROM artist_aliases
    WHERE alias_lower NOT LIKE '%john%'
),
aggregated_aliases AS (
    SELECT 
        artist_name,
        COUNT(*) AS num_aliases,
        STRING_AGG(alias_name, ',' ORDER BY alias_name) AS comma_separated_list_of_aliases
    FROM filtered_aliases
    GROUP BY artist_name
)
SELECT 
    artist_name,
    num_aliases,
    comma_separated_list_of_aliases
FROM aggregated_aliases
ORDER BY artist_name;
```
| artist_name | num_aliases | comma_separated_list_of_aliases |
|-------------|------------:|---------------------------------|
| Anaïs St. John | 1 | Anaïs Brown |
| Andrw John | 2 | El Moncarca de la bachata,Juan Andres Gonzalez Alcantara |
| Barry St. John | 1 | Elizabeth Thompson |
| DJ John | 1 | dj jon |
| Dr. John | 1 | Creaux |
| Elton John | 7 | Ann Orson,Elton Jphn,Reg Dwight,Reginald Dwight,Reginald Kenneth Dwight,Reginald Kenneth Dwight,エルトン・ジョン |
| Fred St. John | 1 | Frederic L. Hostetler |
| Gregor St John | 1 | Joost Heremans |
| John | 2 | El Sergento,Killer Bob |
| Jon St. John | 2 | Duke Nukem,JSJ |
| Kate St John | 1 | ケイト・セント・ジョン |
| Leee John | 1 | Leee Jon |
| Lil John | 1 | Lil Jon. |
| Mark St. John | 1 | Mark Leslie Norton |
| Mark and John | 1 | ＭＡＲＫ ＡＮＤ ＪＯＨＮ |
| Olivia Newton‐John | 4 | ONJ,オリビア ニュートン ジョン,オリビアニュートンジョン,オリビア・ニュートン・ジョン |
| Persian John | 1 | P.J. |
| Robert John | 3 | Bobby Pedrick,Bobby Pedrick Jr.,Bobby Pedrick, Jr. |
| Scatman John | 1 | Scatman |
