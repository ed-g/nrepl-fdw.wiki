See if we can use this Node.JS NREPL library from within Postgres.

http://npm.taobao.org/package/nrepl-client

One possibility:
  * Have the Multicorn FDW code queue NREPL requests in a table, then NOTIFY Node.JS.
  * Have Node.JS LISTEN for new insertions, act upon them, and UPDATE the results back into the queue. 
  * Multicorn notices that an UPDATE has occurred, then returns the results of its query.