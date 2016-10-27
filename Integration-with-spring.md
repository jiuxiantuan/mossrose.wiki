#### spring configs
```
	<bean id="mossroseConfig" class="com.jiuxian.mossrose.config.MossroseConfigFactory" factory-method="fromClasspathYamlFile">
		<constructor-arg value="mossrose.yaml"></constructor-arg>
	</bean>

	<bean id="mossroseProcess" class="com.jiuxian.mossrose.MossroseProcess">
		<constructor-arg name="mossroseConfig" ref="mossroseConfig" />
		<constructor-arg name="zks" value="localhost:2181" />
	</bean>

	<bean class="com.jiuxian.mossrose.ui.RestMossroseUI">
		<constructor-arg name="jobOperation">
			<bean factory-bean="mossroseProcess" factory-method="getJobOperation" />
		</constructor-arg>
		<constructor-arg name="competitive">
			<bean factory-bean="mossroseProcess" factory-method="getCompetitive" />
		</constructor-arg>
		<constructor-arg name="port" value="7758" />
	</bean>
```

#### Run mossrose process
```
context.getBean(MossroseProcess.class).run();
```