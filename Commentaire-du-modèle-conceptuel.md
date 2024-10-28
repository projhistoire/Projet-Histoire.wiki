# Person

Tout être humain.

###  Propriétés

Nom standard, notice, le sexe, éventuellement la date de mort. Il s'agit d'une classe objet (persistent item)

# Formation

Type de formation qui a été suivie par une personne dans une institution (universitaire ou autre).

# Mission

Mission spatiale qui a été effectuée par une personne. 

# Membership 

Le fait pour une personne d'appartenir à une organisation pendant une période donnée.

# Occupation

Un métier ou tout autre type d'occupation. 

### Propriétés

Nom standard, notice

### Relations 

Une relation réfléxive de spécialisation, termes plus génériques associés à des termes plus précis. Par exemple 'épicier' spécialise le terme de 'négociant'.

# Pursuit 

Le fait d'avoir telle occupation ou activité durant telle période Il s'agit d'une classe temporalité (temporal entity)

Exemple: "Kepler was a mathematics teacher at a seminary school in Graz" (Wikipedia)

### Relations

Une Pursuit peut comprend une et une seule personne, une et une seule occupation (ces deux relations sont nécessaires) et éventuellement on peut associer une (et une seule) organisation auprès de laquelle l'activité est exercée.

Si plusieurs organisation sont concernées par une activité, plusieurs individus de la classe Pursuit seront créées.

# Tag

Un mot clé qui introduit un classement de recherche, généralement lié au questionnement.

### Relations 

Relation reflexive (d'un classe vers elle même) qui créer une taxonomie (i.e. une hiérarchie) de mots clés, les plus généraux étant les parents ou ancêtres des plus spécifiques.

