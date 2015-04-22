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




# Profiling Results for GaussianProcess.predict()
matrix size|Call|Percentage (elapse time) | function 
---------|---------|--------| --------
||1|4.8     |a = dist.cdist ()
||1|8.6     |a = expX[self.D]*np.exp(-0.5*a)
||1|0.2     |mu = np.dot( a.T, self.invQt)
||10|19.6    |aa = self.inputs[:,d].flatten()[None,:] - testing[:,d].flatten()[:,None]
||10|58.5    |c = a*aa.T
||10|2.0     |deriv[:, d] = expX[d]*np.dot(c.T, self.invQt)
