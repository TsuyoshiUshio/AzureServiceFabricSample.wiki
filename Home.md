Programming Microsoft Azure Service Fabric source code revision history
===

1. Chapter 2
===

P34 The first version
---

```
         protected override IEnumerable<ServiceInstanceListener> CreateServiceInstanceListeners()
         {
              return new[]
              {
                  new ServiceInstanceListener(context =>
                     this.CreateServiceRemotingListener(context))
              };
          }
```

[Code Sample](https://github.com/TsuyoshiUshio/AzureServiceFabricSample/commit/4cf37a68634018072b2efeaa6d47709820067e96#diff-4917c635934c89ab3e9c986f5ed42815L36) 


