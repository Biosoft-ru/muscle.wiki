# Muscle data
Для хранения больших файлов создан специальный проект muscle_data
https://github.com/Biosoft-ru/muscle_data

Сейчас он содержит:
### genes_human.csv
список генов, выкачанных из Ensembl (Ensembl genes 98, GRCh38.p13, 67 088 генов)
Список полей:
* Gene stable ID
* Gene description
* Chromosome/scaffold name
* Gene start (bp)
* Gene end (bp)
* Strand
* Gene name
* Transcript count
* Gene type

### genes_human.info
скрипт для копирования CSV данных в БД
COPY genes_human("id", description, chromosome, "start", "end", strand, name, tss_count, type)
FROM 'C:\projects\java\be5_sites\muscle_data\human\genes_human.csv' CSV HEADER;

### counts_GSE120862.csv
файл с данными для counts.
Соглашения:
* CSV формат (PostgreSQL импорт плохо работает с TSV)
* формат <br/> 
`ID,SRR7967699,SRR7967700...`<br/> 
`ENSG00000000003,0,1...`

## Схема counts 
для хранения промежуточных файлов с counts в БД muscle создана 
отдельная схема counts

## GSECounts.java
Java программа, которая по файлу counts генерирует набор SQL выражений для БД:

<br/> `DROP table IF EXISTS counts.counts_GSE120862;`
<br/> `CREATE TABLE counts.counts_GSE120862`
<br/> `(`
<br/>   `ID character(15) NOT NULL, PRIMARY KEY (ID),`
<br/>   `SRR7967699 INT, SRR7967700 INT, ... );`
<br/> `ALTER TABLE counts.counts_GSE120862 OWNER TO muscle; `
<br/> `COPY counts.counts_GSE120862(ID, SRR7967699, SRR7967700, ... )`
<br/> `FROM 'C:\projects\java\be5_sites\muscle_data\human\counts_GSE120862.csv' CSV HEADER;`
<br/> 
<br/> `DELETE FROM gene2counts_human WHERE sample = (SELECT s.ID FROM samples s WHERE s.srr='SRR7967699');`
<br/> `INSERT INTO gene2counts_human (gene, sample, counts) SELECT c.ID, s.id, c.SRR7967699 FROM samples s JOIN counts.counts_GSE120862 c ON s.srr = 'SRR7967699';`

# Загрузка данных
1. выкачать репозиторий muscle_data
2. загрузить список генов, например в PgAdmin<br/>
`COPY genes_human("id", description, chromosome, "start", "end", strand, name, tss_count, type)`
`FROM 'C:\projects\java\be5_sites\muscle_data\human\genes_human.csv' CSV HEADER;`
3. создать в базе данных muscle схему counts
<br/>(у нее должен быть тот же owner, что и у основной схемы, например, muscle)
4. скомпилировать GSECounts.java<br/>
зайти в директорию muscle/util/<br/>
`javac GSECounts.java`
5. сгенерировать набор SQL выражений и сохранить их в файл а<br/>
`java GSECounts C:\projects\java\be5_sites\muscle_data\human\counts_GSE120862.csv >a`
6. скопировать выражения из файла и выполнить их, например, в PgAdmin