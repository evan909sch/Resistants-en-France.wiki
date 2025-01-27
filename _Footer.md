Les différentes occupations des résistants avant la Seconde Guerre mondiale



PREFIX dbr: <http://dbpedia.org/resource/>
PREFIX dbo: <http://dbpedia.org/ontology/>

SELECT DISTINCT ?person ?occupation
WHERE { 
  ?person dbo:wikiPageWikiLink dbr:Category:French_Resistance_members.  # Membres de la Résistance française
  ?person a dbo:Person.
  ?person dbo:occupation ?occupation.  # Récupère les occupations
}
