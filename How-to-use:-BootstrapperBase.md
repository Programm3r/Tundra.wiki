# BootstrapperBase

## Introduction

The following describes what the purpose of the BootstrapperBase is, as well as how to implement it. As we all know, the bootstrapper is responsible for the initialization of an application. I've found myself writing and rewriting numerous bootstrappers, hence the reason for this implementation. It doesn't solve all the bootstrapping issues in XAML based applications, but it's getting close. 

First things first, let's look at the members of the BootstrapperBase:
```csharp
    public abstract class BootstrapperBase
    {
        /// <summary>
        /// The container (Ninject Kernel) used to bind the types to the interfaces.
        /// </summary>
        /// <value>
        /// The container.
        /// </value>
        public static IKernel Container { get; private set; }

        /// <summary>
        /// The ninject modules to be loaded by the container (Ninject Kernel)
        /// </summary>
        /// <value>
        /// The modules.
        /// </value>
        public ObservableCollection<INinjectModule> Modules { get; private set; }

        /// <summary>
        /// The ViewModel-Locator that holds the instantiated ViewModels to bind the XAML against.
        /// </summary>
        /// <value>
        /// The view model locator.
        /// </value>
        /// <exception cref="System.Exception">Initialize a new instance of an IKernel (Container) before using the view model locator.</exception>
        public IViewModelLocator ViewModelLocator
        {
            get
            {
                ...
            }
        }

        /// <summary>
        /// Initializes a new instance of the <see cref="BootstrapperBase"/> class.
        /// </summary>
        protected BootstrapperBase()
        {
			...
        }
    }
```
As you probable noticed the base bootstrapper has implementation for the Ninject IKernel as well as the Ninject Modules. Lastly, I have added a view model locator. Seeing that the `BootstrapperBase` won't know which view models will be added / used, it can only provide a mechanism to add the bindings. This removes some of the scaffolding that is required in a bootstrapper.

So to start off with the implementation of the base class, we'll need to create a class derived from BootstrapperBase:
```csharp
    public class Bootstrapper : BootstrapperBase
    {
        ...
    }
```
Going forward, I would like to mentioned that there are two implementation that can be used to get hold of the view models through the bootstrapper:

+ 1: Declare properties of the view models and use the Container to get hold of the instances
 + **Advantage:**
   + Blendability
   + IntelliSense during design time
+ 2: Add the view models instances to the view model locator dictionary
 + **Advantage:**
   + Blendability
 + **Disadvantage:**
   + No IntelliSense during design time - the dictionary within the view model locator (`IViewModelLocator`) makes use of the `dynamic` datatype to store the various instances of the view models. It is my understanding that the designer can't resolve the type during design time. 