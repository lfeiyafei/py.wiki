sqlite，行合并为列

`select a.e,count(distinct a.f),GROUP_CONCAT(distinct a.f)  from ar_20181113 a `
`group by a.e having count(distinct a.f)>1 order by count(distinct a.f) desc`