###URL
官网地址：https://oozie.apache.org
WEB portal :http://localhost:11000/oozie/

###oozie Mapreduce for yarn
job.properties
``` xml
nameNode=hdfs://namenode:8020
jobTracker=rm.node:8050
queueName=default
examplesRoot=examples
oozie.wf.application.path=${nameNode}/user/${user.name}/${examplesRoot}/apps/map-reduce/workflow.xml
outputDir=map-reduce

```

###run
```shell
  oozie job -oozie http://n1.c1.bdc:11000/oozie -config examples/apps/shell/job.properties -run
```
