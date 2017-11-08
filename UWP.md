## UMP
[UMP](https://docs.microsoft.com/en-us/windows/uwp/get-started/universal-application-platform-guide):
   a single binary package for all devices that runs **Windows 10**.

Instead of specifying libraries/header files explicitly, App now specifies API contracts

   1. **API contract** is a (versioned) bundle of functionality
   2. **Platform** is a bundle of contract
   3. **UAP** is a common platform for all Win 10 devices

A single C runtime library binary for all devices running Win10 (its actually part of the OS).

## Underlying API
Apps that target the UWP can call : 
    1. WinRT APIs that are common to all devices
    2. APIs (including Win32 and .NET APIs) that are specific to the class of device that the app is running on.

## device family

A device family : 
   1.  identifies the APIs, system characteristics, and behaviors that you can expect across a class of devices 
   2.  defines a set of APIs (**extension SDK**), is versioned, and is the foundation of an OS.
   3.  determines the set of devices on which your app can be installed from the Store

| device family | OS           |  Devices  | 
| ------------- |:-------------:| -----:|
| desktop  | desktop OS | PCs and tablets |
| mobile   | mobile OS  |   Phones |
| Xbox   | Xbox OS  |   Xbox |
| IoT   | ...  |   ... |

## Is it possible to make a UWP/WinRT service ?

Its not possible to implement traditional windows services using WinRT API. see this (https://stackoverflow.com/questions/10326459/is-it-possible-to-make-a-winrt-service). 

A similar question is here (https://stackoverflow.com/questions/40536376/uwp-app-communication-with-windows-service), 
and more detailed limitations of UWP are listed here (https://stackoverflow.com/questions/36286806/uwp-limitations-in-desktop-apps). 

UWP can call a subset of WIN32 API which do not include service-related API like StartServiceCtrlDispatcher/RegisterServiceCtrlHandler/...  (https://msdn.microsoft.com/library/windows/desktop/mt186421), so we can conclude that it's (at least) not intended to develop Windows services using UWP, though another type of service called Application service is available for UWP, but since this type of service is UWP application by itself, it must also running in sandbox and going to have some trouble accessing USB devices.

## Is it possible to write UWP application service accessing USB device?

Its possible to access USB device directly inside UWP application. so its possible for us to skip writing an Windows service and use UWP app service instead. but our customer also needs to write UWP client to use the service.

see (https://docs.microsoft.com/en-us/windows/uwp/launch-resume/app-services) and (https://docs.microsoft.com/en-us/uwp/api/Windows.Devices.Usb) for detail.

## Is it possible to write UWP application service relying on OpenCL/mediaSDK?

Its possible to call third party DLL from UWP. see (https://docs.microsoft.com/en-us/cpp/cppcx/dlls-c-cx)

## If we use traditional Win32 API, can UWP application using our lib?

Yes, see (https://docs.microsoft.com/en-us/cpp/cppcx/dlls-c-cx)

## Conclusion

Despite all those interesting topics above, one constraint we cannot skip is that our customer will develop services that:

   1. run without anybody logging on
   2. Allow headless operation of machine

which is exactly what Unix daemon or Window service does, UWP? not born for that.
 
