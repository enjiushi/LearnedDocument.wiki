After some googling, I found multiple ways of doing depth reconstruction from depth buffer.

Here are what I think correct:

1. If you deal with non-linear depth in NDC space, then it's exactly the opposite process of non-linear depth generation.

![](https://latex.codecogs.com/gif.latex?z_n%20%3D%20%28A*z_e%20&plus;%20B%29/-z_e)
