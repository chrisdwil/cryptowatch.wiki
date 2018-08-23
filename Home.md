# Decisions Made and Why

Postgresql9.6 - latest version on fbsd server available, can do hybrid relational and json

Config File Syntax - pure json, after reading https://martin-thoma.com/configuration-files-in-python/

CWCryptoWatch class is being designed, the class should cut down on a lot of code re-use and will basically build it to be a code base that will try and call the cache from the local postgresql database first before calling the API at cryptowatch.

Terminal Colors - https://pypi.org/project/colorama/

Danpaquin gdax api - https://github.com/danpaquin/gdax-python

# Other Reads
https://www.endpoint.com/blog/2016/03/03/loading-json-files-into-postgresql-95
https://docs.python.org/3/tutorial/classes.html - building classes
https://wiki.postgresql.org/wiki/Psycopg2_Tutorial - quick tutorial on psycopg2
http://initd.org/psycopg/docs/cursor.html - documentaiton on psycopg2
	http://initd.org/psycopg/docs/usage.html#query-parameters - passing parameters
https://stackoverflow.com/questions/34600003/converting-json-to-string-in-python
https://www.pythonforbeginners.com/cheatsheet/python-file-handling - file handling cheatsheet
https://hashrocket.com/blog/posts/faster-json-generation-with-postgresql - great read on turning queries/rows into json arrays w/ key: value syntax

# Installation

# Future Tasks
Move postgresql to amazon?
Tighten up database security on apps capable of loading vs reading
Sys.stdout and std.err at some point ?

Experiment with different ways to query data from jsonb results column w/o having to use a column for the api call, and/or filter by data in the jsonb results column
