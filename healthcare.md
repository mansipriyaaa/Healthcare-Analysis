***# Creating database***

create database health;

SELECT \* FROM healthcare LIMIT 10;

SELECT COUNT(\*) FROM healthcare;



***#Total patients***

SELECT 

&#x20;   COUNT(\*) AS total\_patients

FROM

&#x20;   healthcare;



***#Readmission Distribution***

SELECT 

&#x20;   readmitted, COUNT(\*) AS total

FROM

&#x20;   healthcare

GROUP BY readmitted;



***#Average Hospital Stay***

SELECT 

&#x20;   round(AVG(time\_in\_hospital),0) AS avg\_stay

FROM

&#x20;   healthcare;

&#x20;   



***#Gender Distribution***

SELECT 

&#x20;   gender, COUNT(\*) AS total

FROM

&#x20;   healthcare

GROUP BY gender;



***#Age group distribution***

SELECT 

&#x20;   age\_group, COUNT(\*) AS total

FROM

&#x20;   healthcare

GROUP BY age\_group;



***#Average stay  by readmission***

SELECT 

&#x20;   readmitted, ROUND(AVG(time\_in\_hospital), 0) AS avg\_stay

FROM

&#x20;   healthcare

GROUP BY readmitted;



***#Medication usage by risk***

SELECT 

&#x20;   readmission\_flag, round(AVG(num\_medications),0) AS avg\_meds

FROM

&#x20;   healthcare

GROUP BY readmission\_flag;







***#Top age groups with high readmission***

SELECT 

&#x20;   age\_group, COUNT(\*) AS high\_risk\_count

FROM

&#x20;   healthcare

WHERE

&#x20;   readmitted = '<30'

GROUP BY age\_group

ORDER BY high\_risk\_count DESC;



***#Patients with high complexity***

SELECT   \*

FROM

&#x20;   healthcare

WHERE

&#x20;   complexity\_score > 50;

&#x20;   

***#High medication flag***

SELECT 

&#x20;   CASE

&#x20;       WHEN num\_medications > 20 THEN 'High'

&#x20;       ELSE 'Normal'

&#x20;   END AS med\_risk,

&#x20;   readmitted,

&#x20;   COUNT(\*) AS total

FROM

&#x20;   healthcare

GROUP BY med\_risk , readmitted;



***#Readmission rate*** 

SELECT 

&#x20;   ROUND(SUM(CASE

&#x20;               WHEN readmitted = '<30' THEN 1

&#x20;               ELSE 0

&#x20;           END) \* 100.0 / COUNT(\*),

&#x20;           2) AS readmission\_rate

FROM

&#x20;   healthcare;

&#x20;   

***#Risk segmentation by age and gender***

SELECT 

&#x20;   age\_group,

&#x20;   gender,

&#x20;   COUNT(\*) AS total,

&#x20;   SUM(CASE

&#x20;       WHEN readmitted = '<30' THEN 1

&#x20;       ELSE 0

&#x20;   END) AS high\_risk

FROM

&#x20;   healthcare

GROUP BY age\_group , gender

ORDER BY high\_risk DESC;



***#Top factors for high risk patients***

SELECT 

&#x20;   round(AVG(num\_medications),0) AS avg\_meds,

&#x20;   round(AVG(num\_lab\_procedures),0) AS avg\_lab,

&#x20;   round(AVG(time\_in\_hospital),0) AS avg\_stay

FROM

&#x20;   healthcare

WHERE

&#x20;   readmitted = '<30';

&#x20;   

***#Ranking top 5 patients by complexity***

SELECT 

&#x20;   patient\_nbr,

&#x20;   complexity\_score,

&#x20;   RANK() OVER (ORDER BY complexity\_score DESC) AS rank\_num

FROM healthcare

Limit 5;



***#Readmission trend by age***

SELECT 

&#x20;   age\_group,

&#x20;   COUNT(\*) AS total,

&#x20;   SUM(CASE WHEN readmitted = '<30' THEN 1 ELSE 0 END) AS high\_risk,

&#x20;   ROUND(

&#x20;       SUM(CASE WHEN readmitted = '<30' THEN 1 ELSE 0 END) \* 100.0 

&#x20;       / COUNT(\*), 2

&#x20;   ) AS percentage

FROM healthcare

GROUP BY age\_group

ORDER BY percentage DESC;



