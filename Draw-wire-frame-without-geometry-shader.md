Draw mesh's wire frame without geometry shader? Can't use polygon mode? There's another way of doing this:

We're gonna need one more attribute, to mark each triangle vertices with (1, 0, 0), (0, 1, 0) and (0, 0, 1). Therefore, when pipeline comes down to fragment shader, we got the interpolated value of those 3 vertices extra attribute of a fragment, and the one lies near edges of a triangle will most likely have one of the component of this interpolated value very close to zero. We can render wire frame using this information.

    half3 edgeModify = fwidth(i.edge);
    half3 edgeComposition = smoothstep(0.0f, edgeModify * _EdgeWidth, i.edge);
    half edgeFactor = min(edgeComposition.z, min(edgeComposition.x, edgeComposition.y));
    fixed4 col = (1.0f - edgeFactor) * _EdgeColor;
    return col;

i.edge is the interpolated value of (1, 0, 0), (0, 1, 0) and (0, 0, 1). "fwidth" here is to guarantee a uniform visual from near to far. If we render wire frame from a very far away distance, the value returned by "fwidth" will be big as well, so the next "smoothstep" shall have a bigger ceiling value to take more i.edge range into it's calculation, and this gives us a clear visual of wire frames even in a distant.

![](https://trello-attachments.s3.amazonaws.com/580342f7a6170d8880b9d9dd/452x548/4cf7cf9f7453b90fa4fb479659ea214c/black_alpha1_width_1.7.png)