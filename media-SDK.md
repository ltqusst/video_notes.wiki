
## HOW media SDK app is calling right va-api


MSDK(intel media SDK） app, usually linked statically against libmfx.a(mfx_dispatcher: under /opt/intel/media/opensource), 
mfxvideo++.h is a thin header-only cpp wrapper to libmfx.a. 

[App] <==MFXxxx API==> [libmfx.a] <== search so files ==> [libmfxhw64-p.so] <==> [libva.so.1]

libmfx.a will assume media SDK's userspace part has been installed and search under following hard-coded location:
       
           /opt/intel/mediasdk/lib64(if mfx_dispatcher is configured as cmake -D__ARCH=intel64) 
       or  /opt/intel/mediasdk/lib32(otherwise)
   
       and it seaches for filename patter satisfy basename.mj.mn where:

            [*]  basename is libmfxhw64-p.so in HW/linux64 cases
            [*]  mj & mn is numbers
            
so it will omit the symbolic link(cause it has  no version), after choose one core MediaSDK libraries, it will dynamically load it and also the dependent libva.so.1 files.

the specific libva dynamically linked is determined by *LD_LIBRARY_PATH*.

actuall driver used by libva is configured through following enviroment variables which will be 
setup by mediaSDK install script:

     $ cat /etc/profile.d/intel-mediasdk.sh 
     #add libva driver path/name exporting for intel media solution
     export LIBVA_DRIVERS_PATH=/opt/intel/mediasdk/lib64  #determines the VA-API-driver used
     export LIBVA_DRIVER_NAME=iHD                         #determines the VA-API-driver used
  
unlike the open-sourced i965/i915 VA-ＡＰＩ-driver,iHD one is the closed-sourced ＶＡ-API-driver for intel HD graphic provided by media ＳＤＫ.

* close-sourced media-SDK requires a special closed-sourced libva version (libva.so.1.9900.0) with new API called vaQueryProcessingRate(). that version must be linked to by symbolic link "/usr/lib64/libva.so.1"

* close-sourced media-SDK has 2 versions, the server(**libmfxhw64-p.so.1.23**) & embeded(**libmfxhw64-p.so.1.24**) versions. 
* server version targets high-end server CPU(Xeon E3 1200/1500 & 5th 6th Core), so it used AVX instructions to optimize, and it uses libva version **MediaServerStudioEssentials2017R3/SDK2017Production16.5.2/Generic/intel-linux-media_generic_16.5.2-64009_64bit/usr/lib64/libva.so.1.9900.0**
* embedded version targets low-end Celeron/Atom/Pentium CPU, less instruction sets required. but it requires a special vaCreateSurfaces@VA_API_0.33.0, which exists in  **Unified_3D_MR3.1/intel-linux-ufo-yocto_bxt-16.7.3-64751-ubit-64bit/usr/lib/libva.so.1.9900.0**

 So closed-sourced version is using its own version of libva(v0.99) & VA-API driver(iHD), also two versions of them separately for embedded(low-end CPU) & server(hi-end CPU).

**Also, kernel patches on top of 4.4.0 is absolutely necessary for media SDK to work.**



