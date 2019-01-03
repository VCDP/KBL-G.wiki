# Configuration
## HOST
- CPU: Intel Corporation Xeon E3-1200 v6/7th Gen Core Processor Host Bridge/DRAM Registers [8086:5910]
- Intel GPU:  Intel Corporation Device [8086:591b]
- AMD GPU: [Pass through to VM]
- OS version: Ubuntu 18.04.1 LTS
- Kernel version: 4.19.0
- QEMU emulator version 2.11.1(Debian 1:2.11+dfsg-1ubuntu7.9)

Add the following command in Qemu to pass through AMD PCI to VM:
```sh
-vga none \
-device vfio-pci,host=01:00.0,id=hostdev0,bus=pci.0,addr=0x06,x-vga=on \
```

## VM
- OS version: Ubuntu 16.04.4 LTS
- AMD GPU: Advanced Micro Devices, Inc. [AMD/ATI] Vega [Radeon RX Vega M] [1002:694c]
- Kernel version: 4.19.0
- AMD Vega Driver: amdgpu-pro-18.30-633530
- Mesa version: Mesa 18.1.0-rc4

Run the following command to share display to docker.
```sh
$ xhost +
```

## Docker
- OS: Ubuntu 16.04.5
- AMD Vega Driver: amdgpu-pro-18.30-633530 [shared the VM's]
- Mesa version: mesa-18.2.2
- AMD GPU: Advanced Micro Devices, Inc. [AMD/ATI] Device [1002:694c]
- OpenGL renderer string: AMD VEGAM (DRM 3.27.0 AMD 18.30 , 4.19.0, LLVM 6.0.1)
```sh

$ ll /dev/dri/
crw-rw----  1 root video 226,   0 Dec 28 22:15 card0
crw-rw----  1 root video 226, 128 Dec 28 22:15 renderD128
```
Install Mesa in Docker:
```sh
sudo apt-get install -y mesa-utils
sudo apt-get install -y mesa-utils-extra
sudo apt-get install -y vulkan-utils
sudo apt-get install -y pkg-config libxdamage-dev libx11-xcb-dev libxcb-glx0-dev \
libxcb-dri2-0-dev libxcb-xfixes0-dev libxcb-dri3-dev libxcb-present-dev \
libxshmfence-dev libxrandr-dev libexpat1-dev python-mako llvm-6.0-dev

wget https://mesa.freedesktop.org/archive/mesa-18.2.2.tar.gz
tar xvzf mesa-18.2.2.tar.gz
cd mesa-18.2.2
./configure --with-gallium-drivers=radeonsi --with-vulkan-drivers=radeon --with-llvm-prefix=/usr/lib/llvm-6.0/
make -j8
sudo make install

export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
export LIBRARY_PATH=/usr/local/lib:$LIBRARY_PATH
export VK_ICD_FILENAMES=/usr/local/share/vulkan/icd.d/radeon_icd.x86_64.json
```

# Sanity Test
the tests: [since docker can’t support the display, we assigned the VM display host to Docker]

## Glxinfo
```sh
$ glxinfo | grep opengl -i
OpenGL vendor string: X.Org
OpenGL renderer string: AMD VEGAM (DRM 3.27.0, 4.19.0, LLVM 6.0.0)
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
```

## CTS test cases
### OpenGL CTS env setup:
```
git clone https://github.com/KhronosGroup/VK-GL-CTS
cd VK-GL-CTS
python external/fetch_sources.py
mkdir build && cd build
cmake -DCMAKE_LIBRARY_PATH=/usr/local/lib/ -DCMAKE_INCLUDE_PATH=/usr/local/include ..
make -j8
```
### VK-GL-CTS Wiki for run the test case:
```
- https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/openglcts/README.md
- https://github.com/KhronosGroup/VK-GL-CTS/blob/master/external/vulkancts/README.md
```

### Part of OpenGL CTS test result:
```
Test case 'KHR-GL32.shaders30.declarations.declarations.redeclare_gl_FragColor'..
  Pass (Pass)
Test case 'KHR-GL32.shaders30.declarations.declarations.redeclare_gl_FragData'..
  Pass (Pass)
Test case 'KHR-GL32.CommonBugs.CommonBug_GetProgramivActiveUniformBlockMaxNameLength'..
  Pass (Pass)
```

### Part of  Vulkan CTS test result:
```
Test case 'dEQP-VK.binding_model.descriptorset_random.sets32.constant.ubolimithigh.sbolimithigh.imglimitlow.noiub.frag.0'..
  Pass (Pass)
Test case 'dEQP-VK.binding_model.descriptorset_random.sets32.constant.ubolimithigh.sbolimithigh.imglimitlow.noiub.vert.0'..
  Pass (Pass)
```