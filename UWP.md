## UMP
[UMP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide):

   a single binary package for all devices that runs **Windows 10**.

Instead of specifying libraries/header files explicitly, App now specifies API contracts

   1. **API contract** is a (versioned) bundle of functionality
   2. **Platform** is a bundle of contract
   3. **UAP** is a common platform for all Win 10 devices

A single C runtime library binary for all devices running Win10 (its actually part of the OS).




## device family

A device family : 
   1.  identifies the APIs, system characteristics, and behaviors that you can expect across a class of devices 
   2.  defines a set of APIs (**extension SDK**), is versioned, and is the foundation of an OS.
   3.  determines the set of devices on which your app can be installed from the Store

| device family | ＯＳ           |  Ｄevices  | 
| ------------- |:-------------:| -----:|
| desktop  | desktop OS | PCs and tablets |
| mobile   | mobile OS  |   Phones |
| Xbox   | Xbox OS  |   Xbox |
| IoT   | ...  |   ... |

