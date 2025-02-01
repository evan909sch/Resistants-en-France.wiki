### Carrière militaire et récompenses 


SELECT p.name,  p.branch,  p.grade,  p.begin_date, a.type_of_awards 
FROM military_branch p 
JOIN military_awards a 
ON p.pk_military_branch = a.pk_military_awards