
Here is the settings necessary to run Bloqly single node application in your favorite IDE.

Main class:

`org.bloqly.machine.test.TestApplication`

VM options: 

`-Dspring.config.location=./demo/home/test/config/bloqly-config.yaml,classpath:application.yaml`

`-Dspring.profiles.active=test-node`

Environment variables:

`LOG_PATH=./logs`

`BLOQLY_HOME=./demo/home/test`

Screenshot of working Intellij IDEA settings:

![](https://i.imgur.com/QeiUubn.png)