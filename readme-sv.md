# Serve 1.0.1

Inbyggd webbserver. Tillägg för Yellow. Utvecklad av Anna Svensson.

<p align="center"><img src="screenshot.png" alt="Skärmdump" /></p>

## Hur man installerar ett tillägg

[Ladda ner ZIP-filen](https://github.com/annaesvensson/yellow-serve/archive/refs/heads/main.zip) och kopiera den till din `system/extensions` mapp. [Läs mer om tillägg](https://github.com/annaesvensson/yellow-update/tree/main/readme-sv.md).

## Hur man startar en webbserver

Du kan starta en webbserver på [kommandoraden](https://github.com/annaesvensson/yellow-install/tree/main/readme-sv.md#hur-man-använder-kommandoraden).  Den inbyggda webbservern är praktisk för utvecklare och formgivare. Detta ger dig möjlighet att redigera din webbplats på din dator och ladda upp den till din webbserver senare. Öppna ett terminalfönster. Gå till installationsmappen där filen `yellow.php` finns. Skriv `php yellow.php serve`, du kan valfritt ange en URL. Öppna en webbläsare och gå till URL:en som visas.

## Exempel

Starta webbserver på kommandoraden:

`php yellow.php serve`  

Starta webbserver på kommandoraden, olika URL:

`php yellow.php serve http://localhost:8000/`  
`php yellow.php serve http://localhost:8080/`  
`php yellow.php serve http://localhost:8888/`  
