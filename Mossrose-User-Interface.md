## User Interface
#### Add mossrose-ui
```
<dependency>
  <groupId>com.jiuxian</groupId>
  <artifactId>mossrose-ui</artifactId>
  <version>1.1.5-RELEASE</version>
</dependency>
```

#### new RestMossroseUI
```
MossroseProcess process = ...
RestMossroseUI ui = new RestMossroseUI(process, 7758);
process.run();
```

#### Access UI
```
http://localhost:7758/all
```

#### More about mossrose ui
[Mossrose UI](https://github.com/jiuxiantuan/mossrose-ui)