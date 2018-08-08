# Why OrientDB?
I like OrientDB because it uses SQL & it is quite fast for event insertion. Another nice feature is its ["Live-Query"](https://www.orientdb.com/docs/last/java/Live-Query-Intro.html), which is event-driven rather than constant polling of database. So let's say, for every ProcessCreate inserted, you want to extract the Hash checksums to match against threat feeds, you should do that with Live-Queries.

Analytics is all about asking question & (dis)proving based on evidence in the form of data & observations (rather than ego). So let's start with some basics...

# Which is the ROOT (ProcessCreate) node?

`traverse out('ParentOf') from (select from processcreate where ParentImage = 'System' order by id desc limit 1)`

The id field is the "inserted" unix timestamp long (number). ProcessCreate is an important event, many of the other event-types are related to it.

The inner statement basically means find one latest processcreate event with ParentImage = 'System'. The outer statement uses [TRAVERSE](https://www.orientdb.com/docs/last/sql/SQL-Traverse.html) out of the relationship class 'ParentOf'. **_Note that property (field) names & values are case-sensitive._**   

# Which is the Parent Process of...

`select from parentof where in IN (select from processcreate Where Image.toLowerCase() containstext 'notepad.exe')`

No it is not a typo, the first "in" refers to the @rids of ProcessCreate vertices. This query basically finds the parent of 'notepad.exe', which usually should be 'explorer.exe'. It would be strange if the parent is something else. 

Unlike standard SQL, it is ok to omit * in OrientDB SQL.

# Generalize to any Edge class

`select from processaccessedfrom where out IN (select from processcreate)`

OrientDB edges are bi-directional; vertices & edges are classes. So in this case, I am looking ProcessCreate objects with out-going ProcessAccessedFrom edges.

# Which Processes are accessing another Process(es)?

`select expand(bothE()) from processaccess where in().size() > 0 AND out().size() > 0`

bothE() means both in & out edges with respective size > 0. Expand function will retrieve the various properties for graph engine to display.

This query is also applicable to CreateRemoteThread vertex class, CreatedThread & RemoteThreadFor edge classes. ie. [ProcessCreate1]-CreatedThread->[CreateRemoteThread]-RemoteThreadFor->[ProcessCreate2]

![](img/createremotethread.png)