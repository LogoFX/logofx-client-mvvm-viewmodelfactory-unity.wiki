Usage sample:

Register the implementation into an IoC container.
```
using LogoFX.Client.MvvmViewModelFactory;
using LogoFX.Client.MvvmViewModelFactory.Unity;

iocContainer.RegisterSingleton<IViewModelFactory, ViewModelFactory>();
```

If you use an extensible object you can also use the respective extension
```
using LogoFX.Client.MvvmViewModelFactory.Unity;

var bootstrapper = new Bootstrapper();
bootstrapper.UseViewModelFactory();
```

Then inject the interface into the consumer:
```
using LogoFX.Client.MvvmViewModelFactory;

private IViewModelFactory _viewModelFactory;

public Consumer(IViewModelFactory viewModelFactory)
{
    _viewModelFactory = viewModelFactory;
}

```
