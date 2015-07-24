The top level of BBFrameworks has a few headers that are shared throughout the other modules.

- [BBFrameworksConstants.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBFrameworksConstants.h), provides bundle name constant used elsewhere
- [BBFrameworksMacros.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBFrameworksMacros.h), provides BBWeakify and BBStrongify macros so we don't have rely on ReactiveCocoa just for @weakify and @strongify
- [BBFrameworksFunctions.h](https://github.com/BionBilateral/BBFrameworks/blob/master/BBFrameworks/BBFrameworksFunctions.h), provides a function to access the resources bundle

Clients probably wont use anything except the macros provided in BBFrameworksMacros.h, they are pretty handy.