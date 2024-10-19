#Project 0. Evolution of databases names and impact on database availability


## Research Aim:
Understand the evolution of database names and the impact of the database name on the database availability.

## Research questions:

1.    What is the evolution over time of the number of databases with a pun as a name?

**Hypothesis** : Puns are increasingly used in database names due to a trend towards more casual and humorous naming in tech and academia.

**Methods** : Number of Databases published every year with a normal name vs a pun name

**Potential visualizations** : boxplot or histogram

2.    How many databases with a very high number of citations (more than 100 citations), medium number of citations (100-25) or few citations (less than 25) have a pun as a name?

**Hypothesis** : Databases with pun names  are generally cited less often because they might seem less serious or academic.

**Methods** : Compare how frequently databases with pun names and those without pun names are cited in each category.

**Potential visualizations** : barchat

3. What is the proportion of available/unavailable databases with pun as name?

**Hypothesis** : Databases named with puns are more likely to become unavailable, as they may not be taken as seriously by users.

**Methods** : Determine the ratio of available to unavailable databases for both those with and without pun names.

**Potential visualizations** : piechart

## Dataset description:

2343 entries (1 entry per databases in DB_JL dataset).
Databases never available online were excluded from the dataset.

## Variables included:
- db_id: Unique identifier for the database in JL_DB dataset
- resource_name: Name of the database
- is_a_pun: TRUE if the database name is a pun, FALSE if not
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- first_publication: Date of the first article publication of the database 
- total_citations: Total number of citations of the article(s) describing the database