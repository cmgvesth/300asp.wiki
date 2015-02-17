# Gene cluster analysis

## How to connect from antismash to blast results?
* The inner select statement joins the organism and antismash table based on org_id and adds the organism name from org table
* Distinct makes sure we only compare the names once! Antismash contains these names quite frequently
* The next join will add blast_qseq_jg1 (list of names) line according to the name from the organism table
* Result: Connection from Antismash over organism ids to the names of the blast table (to get the results)

```
select distinct antiorg, org, name, blast_qseq_jg1#
from (
select distinct antismash.org_id as antiorg ,organism.org_id as org, name  from organism
left join antismash using (org_id)) as ta
left join (select distinct blast_qseq_jg1 from blast) as tb on (blast_qseq_jg1=name) ;
```


## Using the connection for antismash info extraction

* The connection we used above can be used in three steps to transfer information from geneclusters from the antismash
* INNER JOIN only retains what is common to both tables
* We first create a table containing the maximum blast p values and their corresponding proteins and then complement this new table with all the rows from the original table
 * We have to do the selection of max values this way because mysql would just pick random entries and combine them with the max value (see [stackexchange topic](http://stackoverflow.com/questions/7745609/sql-select-only-rows-with-max-value-on-a-column) )
* basically this finds the best hits

```
CREATE TABLE antitmp as select org_id, sm_protein_id, concat(org_id, "_", clust_backbone, "_", clust_size,"_" ,sm_protein_id) as clust_id from antismash; # optional: WHERE org_id = %s 
CREATE TABLE antitmp2 as select antitmp.org_id, sm_protein_id, clust_id, name from antitmp join organism using (org_id);
CREATE TABLE antitmp3 as select * from antitmp2 join blast on (sm_protein_id = blast_qseq_jg2 and blast_qseq_jg1 = name);

CREATE TABLE antiblast as select tb.*, max_pident from antitmp3 as tb
inner join(
	select sm_protein_id, blast_sseq_jg1, max(blast_pident) as max_pident from antitmp3 group by sm_protein_id, blast_sseq_jg1
) as ta
on tb.sm_protein_id = ta.sm_protein_id and ta.max_pident = tb.blast_pident and tb.blast_sseq_jg1 = ta.blast_sseq_jg1;

# Now everything in one query:
CREATE TABLE antitmp as select ta.org_id, sm_protein_id, clust_id, name from (select org_id, sm_protein_id, concat(org_id, "_", clust_backbone, "_", clust_size,"_" ,sm_protein_id) as clust_id from antismash) ta join organism using (org_id); # optional, coud insert where statement here, but I prefer to make one large table and then select from that one

CREATE TABLE antitmp2 as select * from antitmp join blast on (sm_protein_id = q_seqkey and q_org = name);

```

## New stuff

* These next lines are just based on each other, that's why I post them all
* This basically looks up if we have antismash hits for our blast results we had from antiblast, if there is NULL it normally means the best hit for that organism is not a gene cluster, but right now we do not have all antismash results in the database, so that is represented by NULL

```
select blast_sseq_jg1, blast_sseq_jg2, organism.org_id from antiblast left join organism on (blast_sseq_jg1 = organism.name);

 select * from (select blast_sseq_jg1, blast_sseq_jg2, organism.org_id as orgid from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id;

 select ta.blast_sseq_jg1, ta.blast_sseq_jg2, ta.blast_qseq_id, antismash.sm_protein_id, antismash.org_id from (select blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id;
```
### Trying task
```

 select ta.blast_sseq_jg1, ta.blast_sseq_jg2, ta.blast_qseq_id, antismash.sm_protein_id, antismash.org_id, concat(antismash.org_id, "_", antismash.clust_backbone, "_", antismash.clust_size ) as clust_id_y from (select blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id;

# This does what I want

select ta.blast_sseq_jg1, ta.blast_sseq_jg2, antismash.sm_protein_id, antismash.org_id, ta.clust_id as clust_id_x, concat(antismash.org_id, "_", antismash.clust_backbone, "_", antismash.clust_size ) as clust_id_y, count(*), blast_qseq_id  from (select blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid, clust_id from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id where org_id!=0 group by clust_id_y;

# Easier to read

select blast_sseq_jg1, found_in_gc from (select ta.blast_sseq_jg1, ta.blast_sseq_jg2, antismash.sm_protein_id, antismash.org_id, ta.clust_id as clust_id_x, concat(antismash.org_id, "_", antismash.clust_backbone, "_", antismash.clust_size ) as clust_id_y, count(*) as found_in_gc, blast_qseq_id  from (select blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid, clust_id from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id where org_id!=0 group by clust_id_y) tc;


```

## Control/ Explore Tables:
1. Count how many hits the gene cluster has in one organism
1. Count how many times a gene from a genecluster is found in another organism
1. Showing occurences where we have more than one hit
1. Showing if I find the same backbone again.... does this really work? Depends on how ids have been created

```
select clust_id,org_id, blast_sseq_jg1, count(*) from antiblast group by blast_sseq_jg1, clust_id;

select clust_id, sm_protein_id , blast_sseq_jg1, count(*) from antiblast group by blast_sseq_jg1, sm_protein_id;

SELECT * FROM (select clust_id, sm_protein_id , blast_sseq_jg1, count(*) as genehits from antiblast group by blast_sseq_jg1, sm_protein_id) ta where ta.genehits != 1;

select * from (select antismash.clust_backbone, ta.clust_id, ta.blast_sseq_jg1, ta.blast_sseq_jg2, ta.blast_qseq_id, antismash.sm_protein_id, antismash.org_id from (select clust_id, blast_sseq_jg1, blast_sseq_jg2, blast_qseq_id, organism.org_id as orgid from antiblast left join organism on (blast_sseq_jg1 = organism.name)) as ta left join antismash on blast_sseq_jg2 = antismash.sm_protein_id and ta.orgid = antismash.org_id limit 20) tc where LOCATE(tc.clust_backbone, tc.clust_id) >1;

```

Things to implement in Mikaels script
```
cursor.execute("select clust_id from antitmp")
UniqueClusters = set(cursor.fetchall())
```