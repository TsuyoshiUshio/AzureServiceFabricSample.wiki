Programming Microsoft Azure Service Fabric source code revision history
===

1. Chapter 2 The First Version
---

### 1.1. P34: ServiceInstanceListener


CalculatorService.cs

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

[Code Sample](https://github.com/TsuyoshiUshio/AzureServiceFabricSample/blob/4cf37a68634018072b2efeaa6d47709820067e96/Chapter02/CalculatorApplication/CalculatorService/CalculatorService.cs#L36-L45) 

### 1.2. P38: RegisterServiceType

Program.cs
```
                ServiceRuntime.RegisterServiceAsync("CalculatorServiceType",
                    context => new CalculatorService(context)).GetAwaiter().GetResult();
```

[Code Sample]
(https://github.com/TsuyoshiUshio/AzureServiceFabricSample/blob/4cf37a68634018072b2efeaa6d47709820067e96/Chapter02/CalculatorApplication/CalculatorService/Program.cs#L24-L25)

2. Chapter 2 The Second version
---

### P39: Add / Subtract methods

```
        public Task<string> Add(int a, int b)
        {
            return Task.FromResult<string>(string.Format("Instance {0} returns: {1}",
                this.Context.InstanceId,
                a + b));
        }

        public Task<string> Subtract(int a, int b)
        {
            return Task.FromResult<string>(string.Format("Instance {0} returns: {1}",
                this.Context.InstanceId,
                a - b));
        }
```
[Code Sample](https://github.com/TsuyoshiUshio/AzureServiceFabricSample/blob/b69faef100b87b2d4ca41942c5230472d229d78e/Chapter02/CalculatorApplication/CalculatorService/CalculatorService.cs#L22-L34)

