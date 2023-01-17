Depuis un échantillon gkg:

Création de contrainte : 
CREATE constraint for (s:Source) require s.commonName is unique;
CREATE CONSTRAINT FOR (p:Person) REQUIRE p.name IS UNIQUE;


Créer les personnes : 
load csv with headers from 'http://localhost:11001/project-2dbdf037-690d-40e5-a7ba-b75903d9e728/df_gkg_with_headers.csv' as row
with split(row.Persons, ';') as names
unwind(names) as name
merge (:Person {name:name})

Créer les Sources : 
load csv with headers from 'http://localhost:11001/project-2dbdf037-690d-40e5-a7ba-b75903d9e728/df_gkg_with_headers.csv' as row
with row.SourceCommonName as scn
merge (:Source {commonName:scn})

Créer la relation entre Personnes et Sources:
load csv with headers from 'http://localhost:11001/project-2dbdf037-690d-40e5-a7ba-b75903d9e728/df_gkg_with_headers.csv' as row
with row.Persons as persons, row.SourceCommonName as scn
unwind split(persons, ';') as person
merge (p:Person {name: person})
merge (s:Source {commonName: scn})
create (s)-[:CITED]->(p)