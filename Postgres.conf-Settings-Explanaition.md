###Konfiguration

##postgresql.conf

#####mac location: ~/Library/Application Support/Postgres/var-9.3/postgresql.conf
#####ubuntu location: /etc/postgresql/9.3/main/postgresql.conf

####shared_buffers (default 24MB)
- Speicherblock, den PostgreSQL nutzt um Requests im Arbeitsspeicher zu halten / laden, die auf kernel buffer oder CPU warten
- Mehr ist nicht immer besser, Werte zwischen 256 MB - 8GB (je nach Datengröße die parallel verarbeitet wird und verfügbarem Gesamtspeicher, Daumenmaß 40% des Gesamtspeichers) sollten aufsteigend getestet werden
- PostgreSQL verlässt sich beim Cache sehr auf das OS, für dieses sollte also noch genügend zur Verfügung stehen
- Gute Möglichkeit des Austestens: sehr hohen Wert setzen, mit ipcs die shared memory usage beobachten und den 1.5 - 2 fachen Wert der Ausnutzung bei starker Benutzung verwenden

###Measure Shared Buffers
~~~SQL
SELECT c.relname, count(*) AS buffers
FROM pg_buffercache b INNER JOIN pg_class c
ON b.relfilenode = pg_relation_filenode(c.oid) AND
   b.reldatabase IN (0, (SELECT oid FROM pg_database
                         WHERE datname = current_database()))
GROUP BY c.relname
ORDER BY 2 DESC
LIMIT 10;
~~~

####effective_cache_size (default 128MB)
- Gibt die Speichermenge an, die das Betriebssystem für PostgreSQL in den "härtesten Zeiten" zur Verfügung stellen wird
- Danach wird unter anderem der Query Plan generiert
- Sollte fast ganzer RAM sein abzüglich der Menge, die für andere Anwendungen notwendig ist
- Sollte >= shared_buffers sein

####Fsync and the WAL files
- Write Ahead Logging bedeutet, dass Änderungen immer direkt zurück auf die Festplatte geschrieben werden
Wenn der Server nie ausfallen wird, nie ohne Strom sein wird kann WAL deaktiviert werden für mehr Schreibperformance
- fsync=off
- synchronous_commit=off
- full_page_writes=off

####random_page_cost
- Gibt die Kosten an, die es dauert ein zufälliges Tupel zu finden, Standardwert orientiert sich an langsamen Festplatten
- Dient zur Optimierung des Query Plans
- Genauer Wert sollte durch Tests gefunden werden (welcher Wert für die Queries die besten Ergebnisse liefert)

####Vacuum_mem
- Speichermenge für die Garbage Collection, sollte jedoch nicht zu hoch gewählt werden
- Ein größerer Wert ermöglicht größere Blöcke gleichzeitig zu analysieren

####maintenance_work_mem (default 16MB)
- Muss bei Read-Only Datenbanken nicht zu groß sein
- Speicherreservierung für Vacuum etc. 

####sort_memory
- Sinnvoll bei vielen GROUP BY or ORDER BY statements
- Wert gilt jedoch pro Operation, nicht Gesamt! Also Vorsicht, dass damit nicht zu viel Speicherplatz verbraucht wird

####checkpoint_segments
- Sollte ein hoher Wert sein für READ-Only Datenbanken um eine sehr schnelle Garbage Collection zu ermöglichen und einen möglichst kurzen FREEZE

###Betriebssystem
- OS File-System
- noatime deaktivieren damit access time bookkeeping deaktiviert ist
- XFS ist wahrscheinlich bestes Dateisystem

###Kernel
~~~
echo 1073741824 > /proc/sys/kernel/shmmax
echo 2097152 > /proc/sys/kernel/shmall
echo 0 > /proc/sys/vm/overcommit_memory
echo 20 > /proc/sys/vm/swappiness
~~~

###Netzwerk
- Es sollte überprüft werden ob das Netzwerk ein Bottleneck ist, es also deutlich besser wäre I2B2 und Datenbank auf einer Maschine laufen zu lassen.


###Index
~~~
CREATE INDEX mytable_idx
ON mytable
USING btree (upper(last_name), upper(first_name))
WITH (FILLFACTOR=100);
~~~

###Partitionierung

- Partitionierung bedeutet das Aufteilen von einer großen Tabelle in kleinere physikalisch getrennte Einheiten. 
- Verbessert die Performance wenn eine große Partition alle häufig verwendeten Datensätze enthält, damit der Index in den Arbeitsspeicher passt.
- Vorallem sinnvoll, wenn nicht die ganze Tabelle in den Arbeitsspeicher passt

####Range Partitioning
- Partitionen werden nicht überschneidend nach Wertebereichen angelegt

####List Partitioning
- Partitionen haben explizite Key-Value Listen, welche Tupel in welcher Partition liegen
- To set up a partitioned table, do the following:

###Umsetzung / Beispiel-Code
- Erstelle eine master table, von der alle anderen Partitionen erben
- Diese Tabelle enthält keine Daten
- Definiere keine Constraints auf dieser Tabelle wenn nicht alle Kinder die gleichen Constraints haben sollen
- Indexe oder Unique constraints machen hier auch keinen Sinn
- Erstelle Kind Tabellen, welche von der Master table erben
- Setze nicht überlappende Constraints für die Kindtabellen 
- Beachte, dass constraint_exclusion in der postgresql.conf nicht deaktiviert ist, da sonst keine Optimierungen durchgeführt werden

###Alternative: pg_partman (Github)