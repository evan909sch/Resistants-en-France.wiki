**Liste des Résistants**

PREFIX dbr: <http://dbpedia.org/resource/>

PREFIX dbp: <http://dbpedia.org/property/>

PREFIX dbo: <http://dbpedia.org/ontology/>


SELECT DISTINCT ?person
WHERE { 
  ?person dbo:wikiPageWikiLink dbr:Category:French_Resistance_members. 
  ?person a dbo:Person.
  }
