## Profiling Results for GaussianProcess.predict() (1st)
Call|Percentage (elapse time) | function 
---------|--------| --------
|1|4.8     |a = dist.cdist ()
|1|8.6     |a = expX[self.D]*np.exp(-0.5*a)
|1|0.2     |mu = np.dot( a.T, self.invQt)
|1|5.2     |var=sum(dot())
|10|19.6    |aa = self.inputs[:,d].flatten()[None,:] - testing[:,d].flatten()[:,None]
|10|58.5    |c = a*aa.T
|10|2.0     |deriv[:, d] = expX[d]*np.dot(c.T, self.invQt)

## computational costs 
function|matrix size|computation costs
--------|-----------|-----------------
cdist   |(N,10),(250,10)| N* 250* 10
em      |(N,250),(1)    |N*250
matmul(dot)||
aa   |(250),(N)|250*N
c    |(250,N)(250,N)|250*N


## memory 
problem size = N, parameter numbers P = 10 , M=250

matrix size of 250 * N: aa, a

matrix size of 10 * N:  testing, deriv


N | single | double
----|----|---
1e6|1.9G|3.8G
1e7|19.3G|38.7G






# Line profiler result for python code 1e5, 250, 10
```
Timer unit: 1e-06 s
Total time: 4.99901 s
File: test.py
Function: predict at line 12

Line #      Hits         Time  Per Hit   % Time  Line Contents
==============================================================
    12                                               @profile
    13                                               def predict ( self, testing, do_unc=True ):
    14         1            4      4.0      0.0          ( nn, D ) = testing.shape
    15         1            1      1.0      0.0          assert D == self.D
    16
    17         1            9      9.0      0.0          expX = np.exp ( self.theta )
    18
    19         1       255641 255641.0      5.1          a = dist.cdist ( np.sqrt(expX[:(self.D)])*self.inputs, np.sqrt(expX[:(self.D)])*testing, 'sqeuclidean')
    20         1       456651 456651.0      9.1          a = expX[self.D]*np.exp(-0.5*a)
    21         1            6      6.0      0.0          b = expX[self.D]
    22
    23         1        10274  10274.0      0.2          mu = np.dot( a.T, self.invQt)
    24         1            2      2.0      0.0          if do_unc:
    25         1       321903 321903.0      6.4              var = b - np.sum (  a * np.dot(self.invQ,a), axis=0)
    26                                                   # Derivative and partial derivatives of the function
    27         1          431    431.0      0.0          deriv = np.zeros ( ( nn, self.D ) )
    28
    29        11           21      1.9      0.0          for d in xrange ( self.D ):
    30        10      1033591 103359.1     20.7              aa = self.inputs[:,d].flatten()[None,:] - testing[:,d].flatten()[:,None]
    31
    32        10      2800194 280019.4     56.0              c = a*aa.T
    33        10       112767  11276.7      2.3              deriv[:, d] = expX[d]*np.dot(c.T, self.invQt)
    34        10         7511    751.1      0.2              print deriv[0:10,d]
    35
    36         1            1      1.0      0.0          if do_unc:
    37         1            1      1.0      0.0              return mu, var, deriv
    38                                                   else:
    39                                           	    return mu, deriv
```