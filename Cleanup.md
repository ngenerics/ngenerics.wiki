2018 Cleanup
------------

After a significant amount of years in standing still (being "dead" in open source parlance), it's amazing how much entropy sets in even in a code base that is untouched.  In order to revive the code and make it useful again, some of the following needs to be done:

1. Port to .NET standard
2. CI re-evaluation
3. Fix many many maintenability issues picked up by Sonar (https://sonarcloud.io/dashboard?id=ngenerics-github).


After a significant amount of years in standing still (being "dead" in open source parlance), it's amazing how much entropy sets in even in a code base that is untouched.  In order to revive the code and make it useful again, some of the following needs to be done:

	1. ~~Port to .NET standard~~
	2. CI re-evaluation
	3. Fix many many maintenability issues picked up by Sonar (https://sonarcloud.io/dashboard?id=ngenerics-github).
	4. Clean up naming conventions in tests and documentation
	5. Remove IVisitor pattern in favour of Iterators
	6. Remove ITree abstraction for trees as the abstraction is leaky - rather favour composition over inheritance in this case.
	7. Remove obsolete data structures where the .NET framework provides an alternative.4. Clean up naming conventions in tests and documentation
