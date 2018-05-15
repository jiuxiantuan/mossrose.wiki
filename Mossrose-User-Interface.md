#### new RestMossroseUI
```
MossroseProcess process = ...
RestMossroseUI ui = new RestMossroseUI(process, 7758);
process.run();
```

OR with spring tag
```
<mossrose:ui port="7758" />
```

#### Get runtime info of all jobs
```
http://localhost:7758/all
```

#### Pause all jobs
```
http://localhost:7758/all/pause
```

#### Resume all jobs
```
http://localhost:7758/all/resume
```

#### Get runtime info of a job with group `test` and id `1`
```
http://localhost:7758/test/1
```

#### Run a job with group `test` and id `1` immediately
```
http://localhost:7758/test/1/run
```

#### Pause a job with group `test` and id `1`
```
http://localhost:7758/test/1/pause
```

#### Resume a job with group `test` and id `1`
```
http://localhost:7758/test/1/resume
```

#### Find job metrics
```
http://localhost:7758/metrics
```

#### See cluster info
```
http://localhost:7758/cluster
```