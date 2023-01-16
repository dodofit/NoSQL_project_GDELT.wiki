Depuis un échantillon gkg:

Création de contrainte : 
CREATE constraint for (s:Source) require s.commonName is unique;
CREATE CONSTRAINT FOR (p:Person) REQUIRE p.name IS UNIQUE;


Créer les personnes : 
LOAD CSV WITH HEADERS FROM 'file:///Users/dorianfitton/Documents/Cours_Télécom/NoSQL_project_GDELT/data/df_gkg_with_headers.csv' AS row
WITH split(row.Persons, ';') AS names
UNWIND names AS name
MERGE (:Person {name: name})

Créer les Sources : 
load csv with headers from 'file:///Users/dorianfitton/Documents/Cours_Télécom/NoSQL_project_GDELT/data/df_gkg_with_headers.csv' as row
with row
where row.SourceCommonName is not null
MERGE (s:Source {
    commonName: row.SourceCommonName
    })