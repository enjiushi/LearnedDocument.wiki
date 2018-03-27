After some googling, I found multiple ways of doing depth reconstruction from depth buffer.

Here are what I think correct:

1. If you deal with non-linear depth in NDC space(Already transformed from windows space, like 2.0 * z - 1.0), then it's exactly the opposite process of non-linear depth generation.

            ![](https://latex.codecogs.com/gif.latex?z_n%20%3D%20%28A*z_e%20&plus;%20B%29/-z_e)

   Note: z_e(eye space depth), z_n(NDC space non-linear depth)
   Then, we can extract z_e from:

            ![](https://latex.codecogs.com/gif.latex?z_e%20%3D%20-B/%28A&plus;z_n%29)

   Since:

            ![](https://latex.codecogs.com/gif.latex?A%3D-%28f&plus;n%29/%28f-n%29)
            ![](https://latex.codecogs.com/gif.latex?B%3D-2fn/%28f-n%29)

   We can finally have:
            ![](https://latex.codecogs.com/gif.latex?z_e%3D2fn/%28%28f-n%29z-%28f&plus;n%29%29)


2. Depth value we sampled directly from depth buffer is in window space(from 0 to 1), we have:

            ![](https://latex.codecogs.com/gif.latex?z_n%3Dz_w*2-1)

   Put above equation to No.1's last formula, we have:
            ![](https://latex.codecogs.com/gif.latex?z_e%3Dfn/%28%28f-n%29z_w-f%29)

