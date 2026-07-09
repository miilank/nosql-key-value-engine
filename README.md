### O projektu

Projekat je rađen u okviru predmeta **Napredni algoritmi i strukture podataka**. Cilj je bio implementirati sopstveni Key-Value storage engine, koji se oslanja na LSM (Log-Structured Merge) arhitekturu. Sistem je realizovan kao konzolna aplikacija sa kojom korisnik direktno interaguje kroz komande.

### Osnovne operacije

- **PUT(key, value)** - Upisuje novi zapis u sistem. Ključ je uvek string, dok vrednost može biti niz bajtova ili string koji se interno konvertuje u niz bajtova.
- **GET(key)** - Vraća vrednost povezanu sa zadatim ključem.
- **DELETE(key)** - Logički briše zapis pod datim ključem (kroz tzv. tombstone mehanizam).

Sve tri operacije oslanjaju se na jasno definisan **write path** i **read path**, opisane u nastavku.

### Write path

Redosled kojim se podaci upisuju u sistem:

1. Zahtev (PUT ili DELETE) se prvo upisuje u **Write-Ahead Log (WAL)**, kako bi se osigurala trajnost i mogućnost oporavka u slučaju pada sistema.
2. Nakon potvrde upisa u WAL, podatak se dodaje u **Memtable**, strukturu koja živi isključivo u memoriji.
3. Kada Memtable dostigne unapred definisanu veličinu, njegov sadržaj se sortira po ključu i flush-uje na disk kao novi **SSTable**.

### Read path

Redosled kojim se podaci pretražuju:

1. Prvo se proverava da li se traženi ključ nalazi u **Memtable-u** - ako da, odgovor se vraća odmah.
2. Zatim se proverava **Cache**.
3. Ako ključ nije pronađen ni tu, prelazi se na pretragu **SSTable** fajlova. Za svaki SSTable prvo se učitava njegov **Bloom Filter** kako bi se brzo utvrdilo da li ključ eventualno postoji, bez nepotrebnog čitanja sa diska.
4. Ako Bloom Filter naznači da je ključ moguće prisutan, pretražuje se **Summary** struktura, zatim **Index**, i na kraju se iz **Data** fajla čita konkretna vrednost.

### Komponente sistema

#### Write-Ahead Log (WAL)
Segmentirani log u kojem se svaki zapis čuva zajedno sa CRC checksum-om radi provere integriteta. Segment se ne briše dok podaci koje sadrži nisu trajno prebačeni u SSTable. Zapisi se sa diska učitavaju jedan po jedan, a ne učitavanjem celog segmenta odjednom. Segmenti su fiksne dužine specificirane u blokovima, uz podršku za fragmentaciju zapisa preko granice bloka i padding gde je to potrebno.

#### Memtable
Apstraktna in-memory struktura koja podržava dodavanje i logičko brisanje zapisa. Može biti implementirana kao hash mapa, skip lista ili B-stablo - izbor prepušta se korisniku kroz konfiguraciju. Nakon ponovnog pokretanja sistema, Memtable se popunjava iz WAL-a. Sistem podržava i više paralelnih instanci Memtable-a, pri čemu se flush pokreće tek kada se sve tabele popune.

#### SSTable
Nepromenljiva struktura na disku, sastavljena od pet delova:
- **Data** - sami podaci, čita se blok po blok.
- **Filter** - Bloom Filter svih ključeva iz Data dela.
- **Index** - mapiranje ključa na offset u Data delu.
- **Summary** - proređeni indeks nad Index strukturom (stepen proređenosti je konfigurabilan), sadrži i granice (min/max ključ) fajla.
- **Metadata** - Merkle stablo nad podacima, koristi se za validaciju integriteta i detekciju izmena.

#### Cache
Keš implementiran po **LRU** principu, sa konfigurabilnom maksimalnom veličinom. Vodi se računa da keš ne vraća zastarele vrednosti nakon izmene ili brisanja zapisa.

#### Block Manager i Block Cache
Sav pristup sadržaju fajlova ide isključivo preko Block Manager sloja - direktno čitanje/pisanje fajlova mimo njega nije dozvoljeno. Veličina bloka je konfigurabilna (4KB, 8KB ili 16KB). Block Manager se pri čitanju prvo obraća Block Cache-u (takođe LRU), a tek ako podatka nema u kešu, čita se sa diska.

### Dodatne funkcionalnosti

- **Eksterna konfiguracija** - svi parametri sistema podešavaju se kroz konfiguracioni fajl (JSON), sa podrazumevanim vrednostima definisanim u kodu za sve što nije eksplicitno navedeno.
- **Ograničenje stope pristupa (Rate Limiting)** - implementirano preko **Token Bucket** algoritma, sa podesivim brojem tokena i intervalom resetovanja. Stanje token bucket-a serijalizuje se i čuva u sistemu, ali nije dostupno korisniku kroz obične operacije.
