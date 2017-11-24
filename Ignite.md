## client & server

* By default, all Ignite nodes are started as server nodes, and client mode needs to be explicitly enabled
by config xml
     <bean class="org.apache.ignite.configuration.IgniteConfiguration">
        ...   
        <!-- Enable client mode. -->
        <property name="clientMode" value="true"/>
        ...
    </bean>

***

code config

`    Ignition.setClientMode(true);`
    `// Start Ignite in client mode.`
    `Ignite ignite = Ignition.start();`

create cache

`    CacheConfiguration cfg = new CacheConfiguration("myCache");`
    `IgniteCache<?, ?> cache = ignite.getOrCreateCache(cfg);`
    `// Execute computation on the server nodes (default behavior).`
    `compute.broadcast(() -> System.out.println("Hello Server"));`

***

## client limit
Java

`    IgniteConfiguration cfg = new IgniteConfiguration();`
    `// Configure Ignite here.`
    `TcpCommunicationSpi commSpi = new TcpCommunicationSpi();`
    `commSpi.setSlowClientQueueLimit(1000);`
    `cfg.setCommunicationSpi(commSpi);`
XML

`    <bean id="grid.cfg" class="org.apache.ignite.configuration.IgniteConfiguration">`
      `<!-- Configure Ignite here. -->`
      `<property name="communicationSpi">`
        `<bean class="org.apache.ignite.spi.communication.tcp.TcpCommunicationSpi">`
          `<property name="slowClientQueueLimit" value="1000"/>`
        `</bean>`
      `</property>`
    `</bean>`