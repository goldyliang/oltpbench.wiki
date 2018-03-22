* Build OLTP

  ./ant

* Start Derby DB server

  export DERBY_HOME=<path_to_derby_home>

  java -Dderby.drda.minThrds=50 -Dderby.drda.maxThreads=100 -jar $DERBY_HOME/lib/derbyrun.jar server start

* Load the DB

  ./oltpbenchmark -b tpcc -c config/derby_tpcc_config.xml --create=true --load=true

* Run load test

  ./oltpbenchmark -b tpcc -c config/derby_tpcc_config.xml --execute=true -s 5 -o outputfile

