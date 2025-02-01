### Carrière militaire et récompenses 


SELECT p.name,  p.branch,  p.grade,  p.begin_date, a.type_of_awards 
FROM military_branch p 
JOIN military_awards a 
ON p.pk_military_branch = a.pk_military_awards

Le [résultat(CSV)](https://github.com/evan909sch/Resistants-en-France/blob/main/vue_r%C3%A9sistants_carri%C3%A8re_militaire.csv) ou [PDF](https://github.com/evan909sch/Resistants-en-France/blob/main/vue_r%C3%A9sistants_carri%C3%A8re_militaire.pdf) de cette requête.