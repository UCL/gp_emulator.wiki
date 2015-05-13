## GPU Platforms
### Legion
Specification | Value
--------| --------
Device | "Tesla M2070"
Total amount of global memory |  5375 MBytes (5636554752 bytes)
(14) Multiprocessors x ( 32) CUDA Cores/MP |    448 CUDA Cores
GPU Clock rate |                                1147 MHz (1.15 GHz)
Memory Clock rate |                             1566 Mhz
Memory Bus Width |                              384-bit
L2 Cache Size |                                 786432 bytes
Max Texture Dimension Size (x,y,z)      |        1D=(65536), 2D=(65536,65535), 3D=(2048,2048,2048)
Max Layered Texture Size (dim) x layers  |      1D=(16384) x 2048, 2D=(16384,16384) x 2048
Total amount of constant memory|               65536 bytes
Total amount of shared memory per block|       49152 bytes
Total number of registers available per block| 32768
Warp size|                                     32
Maximum number of threads per multiprocessor|  1536
Maximum number of threads per block|           1024
Maximum sizes of each dimension of a block|    1024 x 1024 x 64
Maximum sizes of each dimension of a grid|     65535 x 65535 x 65535
Maximum memory pitch|                          2147483647 bytes
Texture alignment|                             512 bytes
Concurrent copy and kernel execution|          Yes with 2 copy engine(s)
Alignment requirement for Surfaces|            Yes
Device has ECC support|                        Enabled


My Mac book
------

```
Device 0: "GeForce GT 750M"
  CUDA Driver Version / Runtime Version          7.0 / 7.0
  CUDA Capability Major/Minor version number:    3.0
  Total amount of global memory:                 2048 MBytes (2147024896 bytes)
  ( 2) Multiprocessors, (192) CUDA Cores/MP:     384 CUDA Cores
  GPU Max Clock rate:                            926 MHz (0.93 GHz)
  Memory Clock rate:                             2508 Mhz
  Memory Bus Width:                              128-bit
  L2 Cache Size:                                 262144 bytes
  Maximum Texture Dimension Size (x,y,z)         1D=(65536), 2D=(65536, 65536), 3D=(4096, 4096, 4096)
  Maximum Layered 1D Texture Size, (num) layers  1D=(16384), 2048 layers
  Maximum Layered 2D Texture Size, (num) layers  2D=(16384, 16384), 2048 layers
  Total amount of constant memory:               65536 bytes
  Total amount of shared memory per block:       49152 bytes
  Total number of registers available per block: 65536
  Warp size:                                     32
  Maximum number of threads per multiprocessor:  2048
  Maximum number of threads per block:           1024
  Max dimension size of a thread block (x,y,z): (1024, 1024, 64)
  Max dimension size of a grid size    (x,y,z): (2147483647, 65535, 65535)
  Maximum memory pitch:                          2147483647 bytes
  Texture alignment:                             512 bytes
  Concurrent copy and kernel execution:          Yes with 1 copy engine(s)
  Run time limit on kernels:                     Yes
  Integrated GPU sharing Host Memory:            No
  Support host page-locked memory mapping:       Yes
  Alignment requirement for Surfaces:            Yes
  Device has ECC support:                        Disabled
  Device supports Unified Addressing (UVA):      Yes
  Device PCI Domain ID / Bus ID / location ID:   0 / 1 / 0
  Compute Mode:
     < Default (multiple host threads can use ::cudaSetDevice() with device simultaneously) >

deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 7.0, CUDA Runtime Version = 7.0, NumDevs = 1, Device0 = GeForce GT 750M
```