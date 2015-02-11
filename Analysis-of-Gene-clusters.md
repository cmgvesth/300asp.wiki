# Gene cluster analysis

## How to connect from antismash to blast results?
* The inner select statement joins the organism and antismash table based on org_id and adds the organism name from org table
* Distinct makes sure we only compare the names once! Antismash contains these names quite frequently
* The next join will add blast_qseq_jg1 (list of names) line according to the name from the organism table
* Result: Connection from Antismash over organism ids to the names of the blast table (to get the results)

```
select distinct antiorg, org, name, blast_qseq_jg1#
from (
select distinct antismash.org_id as antiorg ,organism.org_id as org, name  
from organism
left join antismash using (org_id)) as ta
left join (select distinct blast_qseq_jg1 from blast) as tb 
on (blast_qseq_jg1=name) ;
```


## Using the connection for antismash info extraction

* The connection we used above can be used in three steps to transfer information from geneclusters from the antismas
* INNER JOIN only retains what is common to both tables
* We first create a table containing the maximum blast p values and their corresponding proteins and then complement this new table with all the rows from the original table
 * We have to do the selection of max values this way because mysql would just pick random entries and combine them with the max value (see [stackexchange topic](http://stackoverflow.com/questions/7745609/sql-select-only-rows-with-max-value-on-a-column) )

```
CREATE TABLE antitmp as 
select org_id, sm_protein_id, 
concat(org_id, "_", clust_backbone, "_", clust_size) as clust_id 
from antismash

CREATE TABLE antitmp2 as 
select antitmp.org_id, sm_protein_id, clust_id, name 
from antitmp 
join organism using (org_id);

CREATE TABLE antitmp3 as 
select * from antitmp2 
join blast on (sm_protein_id = blast_qseq_jg2 and blast_qseq_jg1 = name);

CREATE TABLE antiblast as 
select tb.*, max_pident from antitmp3 as tb
inner join(
select sm_protein_id, blast_sseq_jg1,
max(blast_pident) as max_pident 
from antitmp3 
group by sm_protein_id, blast_sseq_jg1
) as ta
on tb.sm_protein_id = ta.sm_protein_id and 
ta.max_pident = tb.blast_pident and 
tb.blast_sseq_jg1 = ta.blast_sseq_jg1;
```

## New stuff

* These next lines are just based on each other, that's why I post them all
* This basically looks up if we have antismash hits for our blast results we had from antiblast, if there is NULL it normally means the best hit for that organism is not a gene cluster, but right now we do not have all antismash results in the database, so that is represented by NULL

```
select blast_sseq_jg1, blast_sseq_jg2, organism.org_id 
from antiblast 
left join organism on (blast_sseq_jg1 = organism.name);

select * from (
select blast_sseq_jg1, blast_sseq_jg2, organism.org_id as orgid 
from antiblast 
left join organism on (blast_sseq_jg1 = organism.name)
) as ta 
left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and 
ta.orgid = antismash.org_id;

select ta.blast_sseq_jg1, ta.blast_sseq_jg2, ta.blast_qseq_id, 
antismash.sm_protein_id, antismash.org_id 
from (
select blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid 
from antiblast 
left join organism on (blast_sseq_jg1 = organism.name)
) as ta 
left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and 
ta.orgid = antismash.org_id;
```