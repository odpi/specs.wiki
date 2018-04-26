Meeting Agenda:
1. ODPi Runtime v3 specification, next steps

From BigSQL team (Robin Noble)
In terms of HDP 3.0 and Big SQL we are in the early stages of getting it to compile and run.
The biggest change for us is in Hive 3.0 with ACID tables there are API changes, deprecated code, and package name changes that we had to make changes to Big SQL code to get it to build.
Otherwise most of the base hadoop seems compatible with our existing code
At this point we are not exploiting any of the new features in hadoop but we will be looking at Ozone filesystem
New Features?



2. What components to include? Ranger/Spark? Can we contain?

3. HDP v3 integration
