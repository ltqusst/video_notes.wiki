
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

| MediaSDK version| Server        | Embedded     |
|-----------------|---------------|--------------|
| libmfx          | libmfxhw64-p.so.1.23  | libmfxhw64-p.so.1.24 |
| HW platform     | Xeon E3 1200/1500 & 5th 6th Core(with AVX) | Celeron/Atom/Pentium CPU |
| VA_API_version  | vaCreateSurfaces@@VA_API_0.34.0  | vaCreateSurfaces@@VA_API_0.33.0  |
| libva.so.1 file | MediaServerStudioEssentials2017R3/SDK2017Production16.5.2/Generic/intel-linux-media_generic_16.5.2-64009_64bit/usr/lib64/libva.so.1.9900.0 | Unified_3D_MR3.1/intel-linux-ufo-yocto_bxt-16.7.3-64751-ubit-64bit/usr/lib/libva.so.1.9900.0 |

 So closed-sourced version is using its own version of libva(v0.99) & VA-API driver(iHD), also two versions of them separately for embedded(low-end CPU) & server(hi-end CPU).

**Also, kernel patches on top of 4.4.0 is absolutely necessary for media SDK to work.**

## How to debug the shared library version problem?

Just use LDD debugging tools ［LD_DEBUG］（http://www.bnikolic.co.uk/blog/linux-ld-debug.html）.
for example:

        ./__bin/Debug/sample_decode h264 -i xxx.h264
        [ERROR], sts=MFX_ERR_UNSUPPORTED(-3), Init, m_mfxSession.Init failed at /home/hddls/hdd/tools/MSS/samples-master/samples/sample_decode/src/pipeline_decode.cpp:302
        [ERROR], sts=MFX_ERR_UNSUPPORTED(-3), main, Pipeline.Init failed at /home/hddls/hdd/tools/MSS/samples-master/samples/sample_decode/src/sample_decode.cpp:719

The [ERROR] message doesn't help too much, we need check the dynamic libraries by add LDD_DEBUG env-varible:

     LD_DEBUG=files ./__bin/Debug/sample_decode h264 -i xxx.h264
     19926:	file=/opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24 [0];  dynamically loaded by ./__bin/Debug/sample_decode [0]
     19926:	file=/opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24 [0];  generating link map
     19926:	  dynamic: 0x00007f5b93efa408  base: 0x00007f5b93511000   size: 0x0000000000a06a20
     19926:	    entry: 0x00007f5b9353be10  phdr: 0x00007f5b93511040  phnum:                  7
     19926:	
     19926:	
     19926:	file=libva.so.1 [0];  needed by /opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24 [0]
     19926:	file=libva.so.1 [0];  generating link map
     19926:	  dynamic: 0x00007f5b9350fda0  base: 0x00007f5b932f1000   size: 0x000000000021faa0
     19926:	    entry: 0x00007f5b932f38f0  phdr: 0x00007f5b932f1040  phnum:                  7
     19926:	
     19926:	/opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24: error: symbol lookup error: undefined symbol: vaQueryProcessingRate (fatal)
     19926:	
     19926:	file=/opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24 [0];  destroying link map
     19926:	file=/opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24 [0];  destroying link map
     19926:	
     19926:	file=/opt/yami/vaapi/lib/libva.so.1 [0];  destroying link map
           
Now we know few important facts:

1. the sample_decode APP is using **libmfxhw64-p.so.1.24** under correct path
2. libmfxhw64-p.so.1.24 need **libva.so.1**, but it fails to find symbol **_vaQueryProcessingRate_**
3. the libva.so.1 linked is under path "/opt/yami/vaapi/lib/" which is the **WRONG** open-source version.

After we fix it by changing LD_LIBRARY_PATH setting we got another error:

      /opt/intel/mediasdk/lib64/libmfxhw64-p.so.1.24: error: relocation error: symbol vaCreateSurfaces, version VA_API_0.33.0 not defined in file libva.so.1 with link time reference (fatal)

Checking the API function by 

       readelf -s /usr/lib64/libva.so.1 | grep vaCreateSurfaces
       39: 0000000000006ce0    85 FUNC    GLOBAL DEFAULT   11 vaCreateSurfaces@VA_API_0.32.0
       121: 00000000000049b0   333 FUNC    GLOBAL DEFAULT   11 vaCreateSurfaces@@VA_API_0.34.0

Now its very clear that mfx lib we are using is a embedded version, but the libva supplied is a server-version. 
Also note that a file or symbolic link **libva.so.1** is required in search path.

## Gstreamer plug-in

There is a wonderful implementation:

https://github.com/ishmael1985/gstreamer-media-SDK

https://github.com/ph0b/gstreamer-media-SDK

https://software.intel.com/en-us/forums/intel-media-sdk/topic/671210


sudo apt install libgstreamer-plugins-base1.0-dev
sudo apt install libgstreamer-plugins-bad1.0-dev

## Sharing output buffer with OpenCL
On Windows:

https://software.intel.com/en-us/articles/sharing-surfaces-between-opencl-and-directx-11-on-intel-processor-graphics

https://software.intel.com/en-us/articles/opencl-and-intel-media-sdk

On Linux:

https://www.freedesktop.org/wiki/Software/Beignet/howto/libva-buffer-sharing-howto/
