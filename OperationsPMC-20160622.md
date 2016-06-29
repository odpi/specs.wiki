# Notes from the ODPi Operations PMC 6/22 meeting

**Attendees**: Tim Thorpe, Scott Gray, Yusaku Sako, Roman Shaposhnik, Raj Desai

### 1)Status of remaining Ambari issues and upcoming Ambari release.

The issues between AMBARI-12885 and AMBARI-14854 have been resolved.  AMBARI-12885 will be delivered and AMBARI-14854 will be enhanced to cover installing extensions.

Follow up on DB error with 12885.

>> This was not an issue.  You can't apply a new jar with  AMBARI-12885 on a DB built prior to AMBARI-12885.


### 2)Determine edits needed in draft Ambari spec.

Tim completed wiki changes for upgrade and extensions.

Jayush started wiki update for the management packs.  Sumit will get a target date.   Yusaka will follow up. Sumit wasn't able to attend. 

Need to split the spec into what the distribution must do and what the services (or custom services) need to do.

We will move the spec out to google docs so we can have multiple people working on this spec and then move it back once we have it stabilized.  Tim will put it up on google doc.

>> https://docs.google.com/document/d/12FAckmGK-DySmus67djYXyjcmZ9H40Ba11yCovwuTOs/edit?usp=sharing

Stack delivery mechanism need to decide on an approach.  Management packs, extensions, dump of services directly into stacks/<stack-name>/<stack-version>.  

Should we limit the ambari version to a minimum of 2.4.  This means we could build a custom service for 2.4 and we'd need to test whether that custom service is compatible.


### 3)Determine a strategy for building tests and identify people to participate in the process.

Hack-a-thon – Roman volunteered to host it.  Raj is on board.  Roman will check everyone's availability during the first two weeks of July via Doodle.


### 4)Determine remaining steps to getting Ambari into the reference build.​

We discussed the progress of getting Ambari into the reference build. Raja Aluri of Hortonworks has agreed to review the existing patch from Cos. Alan will check back with Raja on his progress.


