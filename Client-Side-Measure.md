All Measures con't be executed in Server side. It's the case for example for Direct Measure which have to collect directly some data in physical world. To adress this, the Measure Platform provide an Agent, deploy on client side which allow to execute standard measure on client.

# Install Agent



**Configure the Agent**

| Property|   Description|
|----------|-------------|
| measure.repository.path|Path of local directory containing measures| 
| measure.server.adress|Ip of MeasurePlatform Server| 
| measure.agent.name|Name of the Agent| 

Example : 

```
measure.repository.path=/home/measure/storage           
measure.server.adress=xxx.xxx.xxx.xxx/measure                 
measure.agent.name= MyAgent
```

# Build Agent

> mkdir ./measure-agent
> cd ./measure-agent
> git clone https://github.com/ITEA3-Measure/MeasureAgent.git
> mvn package

# Deploy a Measure

# Start Agent

# Configure Measure Instance