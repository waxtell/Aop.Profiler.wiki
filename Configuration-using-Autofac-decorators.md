``` csharp
contBuilder
	.RegisterType<ThingToProfile>()
	.Named<IThingToProfile>(nameof(IThingToProfile))
	.InstancePerDependency();

// Register the event batch processor.  It can be shared by any profiler adapter.
contBuilder
	.Register(context => Process.Batch(BatchHandler, 10, TimeSpan.FromSeconds(10), 1000))
	.As<IProcessProfilerEvents>()
	.SingleInstance();

// Register the adapter separately.  Once registered, the adapter can adapt as many instances as is necessary.
contBuilder
	.Register
	(
		context => new PerMethodAdapter<IThingToProfile>(context.Resolve<IProcessProfilerEvents>())
				.Profile(x => x.MethodToProfile(It.IsAny<int>()))
	)
	.As<IProfilerAdapter<IThingToProfile>>()
	.SingleInstance();

contBuilder
	.RegisterDecorator<IThingToProfile>
	(
		(context, parameters, instance) => context.Resolve<IProfilerAdapter<IThingToProfile>>().Adapt(instance),
		nameof(IThingToProfile)
	);
```