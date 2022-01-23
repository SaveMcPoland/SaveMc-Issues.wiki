### Komendy LogBlock
> ### Rollback - Cofnij zmiany terenu
> `/lb rollback <argumenty>`  
> 
> #### Teren
> - X kratek od ciebie `area <radius>`
> - teren zaznaczony w WorldEdit `sel` | `selection`
> - cały świat `world [worldname]`
> 
> #### Czas  
> Aby wyszukać tylko zmiany bloków nowsze niż określony czas.   
> Akceptowane składnie to:
> - `4 minutes` | `5 hours` | `6 days`
> - `7m` | `5h` | `3d` | `4m5h6d` | `5d40m`
> - `12:00:00` | `22.05.2011` | `22.05.2011` | `12:00:00`
> 
> #### Filter
> * `player [name1] {<name2>}`
> 
>     > Aby wyszukać jednego lub więcej graczy, także graczy z otoczenia, takich jak Fire lub LavaFlow <br />
>     > Użyj `!przykladowy_gracz`, aby wyszukać wszystkich graczy oprócz "przykladowy_gracz"<br />
> 
> * `block [material1] {<material2>}`
> 
>     > Wyszukiwanie tylko określonego typu bloku<br />
>     > Użyj `!material1`, aby wyszukać wszystkie bloki z wyjątkiem "material1"<br />
> #### Typ
> * `entities [entityType1] {<entityType2>}`
> 
>     > Wyszukiwanie tylko określonych jednostek (np. armor_stand)<br />
>     > Użyj `!entityType1`, aby wyszukać wszystkie jednostki z wyjątkiem "entityType1"<br />

### Przykładowe Użycie Rollback
```
/lb rollback area 5 time 1h

Cofnij zmiany terenu w obrębie 5 kratek 
w czasie 1 godziny
```
```
/lb rollback area 5 time 1d2h player Rollczi

Cofnij zmiany terenu w obrębie 10 kratek 
w czasie 1 dnia i 2 godzin 
tylko te które wykonał gracz Rollczi
```
```
/lb rollback selection time 3d2h player Rollczi block dirt

Cofnij zmiany terenu w obrębie 10 kratek 
w czasie 3 dni i 2 godzin
tylko te które wykonał gracz Rollczi
tylko te które dotyczą bloków typu dirt
```
```
/lb rollback selection time 3d2h player Rollczi Fire block dirt

Cofnij zmiany terenu w obrębie 10 kratek 
w czasie 3 dni i 2 godzin
tylko te które wykonali gracze Rollczi i Fire
tylko te które dotyczą bloków typu dirt
```
```
/lb rollback area 2 entities armor_stand time 100d

Cofnij zmiany terenu w obrębie 2 kratek 
w czasie 100 dni
tylko te które dotyczą stojaków na zbroję
```
Po wykonaniu komendy<br>
![image](https://user-images.githubusercontent.com/49173834/135727770-54e8e1ad-0c48-4b7d-8067-b22f2d9d8a4f.png)<br>
Akceptacja wykonania `/yes`<br>
![image](https://user-images.githubusercontent.com/49173834/135727772-6b06272f-2018-4a17-b2c3-9acbc6badae0.png)<br>
