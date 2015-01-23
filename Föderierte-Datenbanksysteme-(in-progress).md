## About
Bei föderierten Datenbanksystemen geht es um die Integration bereits bestehender, unabhängig voneinander entstandener Systeme. 

- Integrationsproblemen
- Multidatenbanksprachen

In der Regel existiert ein globales Schema (unser bisheriges), das die zugrundeliegenden DBS versteckt.

## Informationen

- [Amazon Buch](http://www.amazon.de/F%C3%B6derierte-Datenbanksysteme-Datenintegration-Stefan-Conrad/dp/3540631763/ref=sr_1_1?ie=UTF8&qid=1421934731&sr=8-1&keywords=f%C3%B6derierte+datenbanksysteme)
- JDBC Driver HPCC: [Source Code](https://github.com/hpcc-systems/hpcc-jdbc) &
[Download](http://hpccsystems.com/products-and-services/products/plugins/JDBC-Driver)
- JDBC Driver PostgreSQL: [Source Code](https://github.com/pgjdbc/pgjdbc) &
[Download](https://jdbc.postgresql.org/)

## Arbeitsschritte

1. Variante (eigenen JDBC-Driver entwickeln)
- biete API eines JDBC Drivers für i2b2
- erkenne angefragte Tabellen
- rufe API der JDBC Driver von PostgreSQL bzw. HPCC passend auf
- erkenne Deadlocks etc.

2. Variante (Datenbanken beim Deployen angeben)
- für CRC
   - etc/jboss/crc-ds.xml
   - etc/spring/CRCLoaderApplicationContext.xml
   - beim Demo-Datensatz auf HPCC umstellen
       - build.properties anpassen
   - (zunächst mit Oracle prüfen, bis HPCC JDBC-Treiber verfügbar)