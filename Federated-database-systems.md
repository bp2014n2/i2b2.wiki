## About
Federated database systems are used to integrate existing, independent sources of data in order to allow an abstract access.

- Integrationsproblem
- Multidatenbanksprachen

In general there is a global database scheme (in our case the existing one) that hides the different underlying database systems.

mediator-basiertes Informationssystem

Föderierte DBS entstehen in der Regel durch Zusammenschluss von verschiedenen DBS, dadurch häufig strukturelle Konflikte, Heterogenitätskonflikte etc. Spielen bei uns keine Rolle

Welche Probleme bringen föderierte Datenbanksysteme?
- keine globale Transaktionalität
- fehlende Deadlockerkennung

daher notwendig:
- Scheduling
- Synchronisation (Sperren, …)
- Recovery-Mechanismen

## Roadmap

1. Implement HPCC-conform SQL-syntax in i2b2
   - based upon implementation for PostgreSQL
2. Query Optimizing?
   - all temp tables needed?
   - better joining?
   - making syntax clearer?
   - easier query parsing for translation to ECL
   - build a query tree in to optimise db accesses
   - build ECL from query/object tree?
3. Check compatibility of linking i2b2 CRC cell to another database with HPCC (if not, a new JDBC Wrapper has to be implemented)
   - currently just tested with two PostgreSQL databases
   - due to experiences with i2b2: should not be a problem
   - 

## Informationen

- [Amazon Buch](http://www.amazon.de/F%C3%B6derierte-Datenbanksysteme-Datenintegration-Stefan-Conrad/dp/3540631763/ref=sr_1_1?ie=UTF8&qid=1421934731&sr=8-1&keywords=f%C3%B6derierte+datenbanksysteme)
- JDBC Driver HPCC: [Source Code](https://github.com/hpcc-systems/hpcc-jdbc) &
[Download](http://hpccsystems.com/products-and-services/products/plugins/JDBC-Driver)
- JDBC Driver PostgreSQL: [Source Code](https://github.com/pgjdbc/pgjdbc) &
[Download](https://jdbc.postgresql.org/)

## Protocol

1. Variante (eigenen JDBC-Driver entwickeln)
   
   - biete API eines JDBC Drivers für i2b2
   - erkenne angefragte Tabellen (ist Schema gleich "demodata"?)
   - rufe API der JDBC Driver von PostgreSQL bzw. HPCC passend auf
   - erkenne Deadlocks etc.

2. Variante (Datenbanken beim Deployen angeben)

Diese Variante wird mittels zweier Datenbanken in zwei verschiedenen VMs A und B getestet, die eine enthält das Schema i2b2demodata, die andere nicht. In letzterer VM B laufen der Webclient, i2b2 und der JBoss Server. Zur Umsetzung dessen gibt es 2 Ansätze: das Verschieben der gesamten CRC-Zelle auf die VM A oder aber nur das Anlegen des Schemas in VM A. In beiden Fällen muss für die CRC-Zelle in den folgenden beiden Files die DB-Location angegeben werden.
      
- etc/jboss/crc-ds.xml
- etc/spring/CRCLoaderApplicationContext.xml

   a)    nur das Schema i2b2demodata auf 2. Datenbank verschieben
      - in CRC-Zelle zweite Datenbank angeben 
      - JBoss läuft nur auf VM A

   b)    gesamte CRC-Zelle verschieben
      - beim Demo-Datensatz auf HPCC umstellen
          - build.properties anpassen
      - JBoss läuft in beiden VMs A und B
      - (zunächst mit 2 PSQL-Datenbanken prüfen, bis HPCC JDBC-Treiber verfügbar)

### Zwischenergebnis
Zweite Variante in einem Spike getestet (Schema i2b2demodata auf entfernte DB ausgelagert:

in der `i2b2/edu.harvard.i2b2.cc/etc/jboss/crc-ds.xml` folgendes anpassen:

- für die Datasource "QueryToolDemoDS" in der Connection-URL die IP-Adresse der entfernten DB angeben
- dazu muss die entfernte DB von außen erreichbar sein

Skipped testing with Oracle DB because of the complexity setting up Oracle DB. Due to limited time other aspects are more relevant.
