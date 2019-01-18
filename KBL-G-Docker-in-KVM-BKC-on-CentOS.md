## Host

* CPU: Intel(R) Core(TM) i7-8809G CPU @ 3.10GHz
* Processor Graphics: Intel Corporation Device
* Discrete Graphics: AMD Radeon RX Vega M GH Graphics
* OS: CentOS Linux release 7.4.1708 (Core)
* Kernel: 4.19.0
* Hypervisor: KVM
* Qemu: 2.11.2

Note: Add following command in Qemu command line to pass through AMD PCI to VM:

```
-vga none \
-device vfio-pci,host=01:00.0,id=hostdev0,bus=pci.0,addr=0x06,x-vga=on \
```
## VM

* OS: CentOS Linux release 7.4.1708 (Core)
* Kernel: 4.19.0
* AMD GPU Driver: amdgpu-pro-18.40-676022-rhel
* Mesa: 18.1.0-rc4
* OpenGL renderer string: AMD VEGAM (DRM 3.27.0 AMD 18.30 , 4.19.0, LLVM 6.0.1)

```
$ ll /dev/dri/
total 0
crw-rw----+ 1 root video 226,   0 Jan 17 02:52 card0
crw-rw----+ 1 root video 226, 128 Jan 17 02:52 renderD128
```

## Docker

* OS: CentOS Linux release 7.4.1708 (Core)
* Mesa: 18.2.2
* OpenGL renderer string: AMD VEGAM (DRM 3.27.0 AMD 18.30 , 4.19.0, LLVM 6.0.1)

```
# ll /dev/dri/
total 0
crw-rw----. 1 root video 226,   0 Jan 17 09:26 card0
crw-rw----. 1 root video 226, 128 Jan 17 09:26 renderD128
```
### Install amdgpu-pro-18.40-676022-rhel in Docker:

Note: need to install follow package and then install driver

```
rpm -i ./Packages/libXdmcp-1.1.2-6.el7.x86_64.rpm
rpm -i ./Packages/libfontenc-1.1.3-3.el7.x86_64.rpm
rpm -i ./Packages/freetype-2.4.11-15.el7.x86_64.rpm
rpm -i ./Packages/zlib-devel-1.2.7-17.el7.x86_64.rpm
rpm -i ./Packages/freetype-devel-2.4.11-15.el7.x86_64.rpm
rpm -i ./Packages/libXfont2-2.0.1-2.el7.x86_64.rpm
rpm -i ./Packages/pixman-0.34.0-1.el7.x86_64.rpm
rpm -i ./Packages/libXau-1.0.8-2.1.el7.x86_64.rpm
rpm -i ./Packages/libxcb-1.12-1.el7.x86_64.rpm
rpm -i ./Packages/libX11-common-1.6.5-1.el7.noarch.rpm
rpm -i ./Packages/libX11-1.6.5-1.el7.x86_64.rpm
rpm -i ./Packages/libxkbfile-1.0.9-3.el7.x86_64.rpm
rpm -i ./Packages/xorg-x11-xkb-utils-7.7-12.el7.x86_64.rpm
rpm -i ./Packages/xkeyboard-config-2.20-1.el7.noarch.rpm
rpm -i ./Packages/xorg-x11-server-common-1.19.3-11.el7.x86_64.rpm
rpm -i ./Packages/libepoxy-1.3.1-1.el7.x86_64.rpm
rpm -i ./Packages/libepoxy-devel-1.3.1-1.el7.x86_64.rpm
rpm -i ./Packages/mesa-libglapi-17.0.1-6.20170307.el7.x86_64.rpm
rpm -i ./Packages/hwdata-0.252-8.6.el7.x86_64.rpm
rpm -i ./Packages/libpciaccess-0.13.4-3.el7_3.x86_64.rpm
rpm -i ./Packages/libdrm-2.4.74-1.el7.x86_64.rpm
rpm -i ./Packages/mesa-libgbm-17.0.1-6.20170307.el7.x86_64.rpm
rpm -i ./Packages/libxshmfence-1.2-1.el7.x86_64.rpm
rpm -i ./Packages/libXext-1.3.3-3.el7.x86_64.rpm
rpm -i ./Packages/libXxf86vm-1.1.4-1.el7.x86_64.rpm
rpm -i ./Packages/libXfixes-5.0.3-1.el7.x86_64.rpm
rpm -i ./Packages/libXdamage-1.1.4-4.1.el7.x86_64.rpm
rpm -i ./Packages/mesa-libGL-17.0.1-6.20170307.el7.x86_64.rpm
rpm -i ./Packages/xorg-x11-server-Xorg-1.19.3-11.el7.x86_64.rpm
rpm -i ./Packages/glx-utils-8.2.0-3.el7.x86_64.rpm
cd amdgpu-pro-18.40-676022-rhel
./amdgpu-install
```

### Install mesa in Docker:

```
yum install -y glx-utils
yum install -y egl-utils 
yum install -y vulkan
yum install -y gcc zlib zlib-devel xorg-x11-proto-devel libdrm-devel \
libXext libXext-devel libXdamage-devel libXdamage libXfixes libXfixes-devel \
xcb-util xcb-util-devel libxcb-devel libxcb libxshmfence libxshmfence-devel \
libXrandr-devel expat-devel llvm-devel llvm llvm-libs llvm-private \
llvm-private-devel llvm5.0 llvm5.0-devel elfutils-libelf-devel \
python-mako cmake gcc-c++ bison flex

wget https://mesa.freedesktop.org/archive/mesa-18.2.2.tar.gz
tar xvzf mesa-18.2.2.tar.gz
cd mesa-18.2.2
./configure --with-gallium-drivers=radeonsi --with-vulkan-drivers=radeon --with-llvm-prefix=/usr/lib64/llvm5.0/
make -j8
make install

export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=/usr/local/lib:$LIBRARY_PATH
export VK_ICD_FILENAMES=/usr/local/share/vulkan/icd.d/radeon_icd.x86_64.json
```

## Sanity Test

Note: As display not supported by typical docker, it's needed to share VM display to Docker. Run the following command on VM to share display to docker.

```
$ xhost +
```
Run below test cases on docker instance:

### Test 1: Glxinfo
```
# glxinfo | grep opengl -i
OpenGL vendor string: X.Org
OpenGL renderer string: AMD VEGAM (DRM 3.27.0, 4.19.0, LLVM 5.0.1)
OpenGL core profile version string: 4.5 (Core Profile) Mesa 18.2.2
OpenGL core profile shading language version string: 4.50
OpenGL core profile context flags: (none)
OpenGL core profile profile mask: core profile
OpenGL core profile extensions:
OpenGL version string: 4.4 (Compatibility Profile) Mesa 18.2.2
OpenGL shading language version string: 4.40
OpenGL context flags: (none)
OpenGL profile mask: compatibility profile
OpenGL extensions:
OpenGL ES profile version string: OpenGL ES 3.2 Mesa 18.2.2
OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.20
OpenGL ES profile extensions:

```

### Test 2: CTS test

We can run some off screen OpenGL & Vulkan CTS test cases to verify the basic OpenGL render functionality.

#### OpenGL CTS env setup:

```
git clone https://github.com/KhronosGroup/VK-GL-CTS
cd VK-GL-CTS
python external/fetch_sources.py
mkdir build && cd build
cmake -DCMAKE_LIBRARY_PATH=/usr/local/lib/ -DCMAKE_INCLUDE_PATH=/usr/local/include ..
make -j8
```

#### Refer VK-GL-CTS Wiki to run the test cases:

```
- https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/openglcts/README.md
- https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/README.md
```

#### Part of OpenGL CTS test result:

```
Test case 'KHR-GL30.texture_repeat_mode.rgba32ui_49x23_2_repeat'..
  Pass (Pass)
Test case 'KHR-GL30.texture_repeat_mode.rgba32ui_49x23_2_mirrored_repeat'..
  Pass (Pass)
Test case 'KHR-GL30.texture_repeat_mode.depth_component16_49x23_0_clamp_to_edge'..
  Pass (Pass)
```

#### Part of Vulkan CTS test result:

```
Test case 'dEQP-VK.binding_model.shader_access.primary_cmd_buf.sampler_mutable.no_access.multiple_descriptor_sets.single_descriptor.2d_array'..
  Pass (Pass)
Test case 'dEQP-VK.binding_model.shader_access.primary_cmd_buf.sampler_mutable.no_access.multiple_descriptor_sets.single_descriptor.2d_array_base_mip'..
  Pass (Pass)
```