Q1 : afficher le nombre d’articles/évènements qu’il y a eu pour chaque triplet (jour, pays de l’évènement, langue de l’article).

* Global_event_ID (events et eventmentions) pour faire le lien 
* Actor2CountryCode (events)
* Day (dans events)
* MentionDocTone (dans eventmentions)



Q2 : pour un pays donné en paramètre, affichez les évènements qui y ont eu place triés par le nombre de mentions (tri décroissant); permettez une agrégation par jour/mois/année

* Global_event_ID (events et eventmentions) pour faire le lien 
* Actor2CountryCode (events)
* Day, MonthYear, Year (dans events)
* NumMentions (dans events)





Q3 : pour une source de donnés passée en paramètre (gkg.SourceCommonName) affichez les thèmes, personnes, lieux dont les articles de cette sources parlent ainsi que le nombre d’articles et le ton moyen des articles (pour chaque thème/personne/lieu); permettez une agrégation par jour/mois/année.

* DATE
* V2TONE
* SourceCollectionIdentifier
* V2Themes
* DocumentIdentifier (id de la resource, fait le lien avec mentions MentionIdentifier)



Q4 : étudiez l’évolution des relations entre deux pays (specifies en paramètre) au cours de l’année. Vous pouvez vous baser sur la langue de l’article, le ton moyen des articles, les themes plus souvent citées, les personalités ou tout element qui vous semble pertinent.
