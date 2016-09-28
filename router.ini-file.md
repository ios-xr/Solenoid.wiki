Confused about the `router.ini` file? Interested in learning more about exaBGP? This is the wiki page for you!


Let's take a look at an example file:
```
group demo {
        router-id 11.1.1.10;

        process monitor-neighbors {
            encoder json;
            receive {
                parsed;
                updates;
                neighbor-changes;
            }
            run /usr/bin/env python /home/ubuntu/Solenoid/solenoid/edit_rib.py -f '/home/ubuntu/Solenoid/filter.txt';
        }

        neighbor 11.1.1.20 {
                local-address 11.1.1.10;
                local-as 65000;
                peer-as 65000;
        }
}
```

Let's break down what this file is doing. 
```
group demo {
```

Defines the exaBGP group, we can have multiple groups doing different things. We only need one group for our purposes. 

```
router-id 11.1.1.10;
```

Our current router's (the xrv's) ip address.

```
process monitor-neighbors {
```



Review [exaBGP's documentation](https://github.com/Exa-Networks/exabgp/wiki/Controlling-ExaBGP-:-possible-options-for-process) for more details on controlling exaBGP. The options for process are [documented here](https://github.com/Exa-Networks/exabgp/wiki/Controlling-ExaBGP-:-possible-options-for-process).
```
encoder json;
```

We want our data to be encoded in JSON.

```
receive {
         parsed;
         updates;
         neighbor-changes;
}
```

We want to receive parsed data of update type as well as neighbor-changes (connections to and dropped from the neighbor).


