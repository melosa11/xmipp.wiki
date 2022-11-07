## Content
1. [Profiling result](#1-profiling-result)
2. [Testing data](#2-testing-data)
3. [Mapping of variables in models](#3-mapping-of-variables-in-models)

## 1. Profiling result

**Callgrind**

Result of profiling _xmipp_parallel_forward_art_zernike3d_ can be found as [image](https://drive.google.com/file/d/1ofkJxe9qB9NBMp80AKa_rIbjgm96nU3X/view?usp=sharing) or [callgrind file](https://drive.google.com/file/d/1apbD8EHyvqVbJre5DEHFAmhG5faoIGrF/view?usp=sharing).

<br/>

**NVIDIA Nsight system** (v2022.1.3.3+)

Result of profiling _xmipp_cuda_forward_art_zernike3d_ with _simple data_ can be found as [nsys-rep file](https://drive.google.com/file/d/1HI7x_DGgK8Wp_I01eNgW7uO7t04o5i1N/view?usp=sharing).

Result of profiling _xmipp_cuda_forward_art_zernike3d_ with _advanced data_ can be found as [nsys-rep file](https://drive.google.com/file/d/1XbziJGKT8ETFaKX7Yu_1TeZPPt6vyd6F/view?usp=sharing).

<br/>

**NVIDIA Nsight compute** (v2022.1.0.0+)

Result of profiling _xmipp_cuda_forward_art_zernike3d_ with _simple data_ can be found as [ncu-rep file](https://drive.google.com/file/d/1Wvjx32OIvY4MDojPIjVZ2YkewZLGwBju/view?usp=sharing).

Result of profiling _xmipp_cuda_forward_art_zernike3d_ with _advanced data_ can be found as [ncu-rep file](https://drive.google.com/file/d/1SnFPJUAoE0Mz8IdWD-wpt4pY5NFF_yEt/view?usp=sharing).

Result of profiling _xmipp_cuda_forward_art_zernike3d_ with _advanced data_ and one _iteration_ with _memory and compute statistics_ can be found as [ncu-rep file](https://drive.google.com/file/d/1z0RxOJI1uo5uJktx8JyBAfJpRLN7BVyz/view?usp=sharing).

## 2. Testing data
The recommended program for viewing the results is [ChimeraX](https://www.rbvi.ucsf.edu/chimerax/) or [Chimera](https://www.rbvi.ucsf.edu/chimera/).

<br/>

**Simple data** ([link](https://drive.google.com/drive/folders/1CwGcvbR0nVIX6A8cBHUJfZygLZq4EKAJ?usp=sharing)): 

./xmipp_cuda_forward_art_zernike3d  -i input_particles.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.01 --sigma "1.5" --niter 3

[Expected result](https://drive.google.com/file/d/1swr2Po5ZF_jEhE-BLtjZ1Pb0616I0Mz_/view?usp=sharing)

<br/>

**Advanced data** ([link](https://drive.google.com/drive/folders/1oDC6B001Zodu-VcuSzSecd4zGezkc5pa?usp=sharing)): 

./xmipp_cuda_forward_art_zernike3d -i particles.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.001000 --sigma "1.5" --niter 3

[Expected result](https://drive.google.com/file/d/1hLut0vD3L-hKXonEl2o7b-DIWhTJHs61/view?usp=sharing)

<br/>

**Real data** ([link](https://drive.google.com/drive/folders/1W-oJQY3ZQv2hgtyGXXTKGD0S1ctploOu?usp=sharing)):

./xmipp_cuda_forward_art_zernike3d -i corrected_particles.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.000100 --sigma "1.5" --niter 13

[Expected result](https://drive.google.com/file/d/1S4uZJW5K_cFRfDraSO3pyDAIwIYomy00/view?usp=sharing)

<br/>

**Real data with Zernike usage** ([link](https://drive.google.com/drive/folders/1kg7cQA4-rle3ScArPDNdg9vO04bdD5Tz?usp=sharing)):

./xmipp_cuda_forward_art_zernike3d -i corrected_particles.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.000100 --sigma "1.5" --niter 13 --useZernike --l1 3 --l2 2

[Expected result](https://drive.google.com/file/d/1ec2YtEsiNB_CZ6u2_IfIo26Wtux8m3us/view?usp=sharing)

<br/>

**Apoferritine 150k images** (dherreros/Datasets/Apoferritine):

./xmipp_cuda_forward_art_zernike3d -i particles_150k.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.000010 --sigma "1.5" --niter 10

[Expected result](https://drive.google.com/file/d/1xRVkSJWnjEGq-c4g50rZ2dK_5k95o01y/view?usp=share_link)

<br/>

**Apoferritine 3000k images** (dherreros/Datasets/Apoferritine):

./xmipp_cuda_forward_art_zernike3d  -i particles_3000k.xmd -o final_reconstruction.mrc --odir ./ --step 2 --regularization 0.000010 --sigma "1.5" --niter 13

Expected result (TBD)

## 3. Mapping of variables in models
The following tables show the layout of the former and the future data types as planned before the actual rewriting of the code. Currently out of date as they were not updated since.

**ForwardModel**
| Variable name |  CPU Data type | CUDA Support |  Alternative Type |  Thesis type  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|gx, gy, gz 		| float 				| OK  |
|VRecMask	 	| MultidimArray<int>			| ?|
|img_idx 		| int 					| OK|
|sigma 			| std::vector<float> | *float?		| ?|
|sigma_mask		| float 				| OK|
|it 			| std::vector<float>::iterator		| ?|
|mP, mW, mV		| MultidimArray<float>			| ?	| float*
|P, W			| std::vector<Image<float>>		| ?|
|usesZernike		| bool					| OK|
|k2, k2i2, r2		| int					| OK|
|kr, ir, jr, rr		| float					| OK|
|idx			| size_t				| OK|
|vL1, vN, vL2, vM	| IVector				| ?	| int4*		| zshparams
|l1, n, l2, m 		| int 					| OK|
|zsph			| float					| OK|
|clnm 			| std::vector<float> | *float?		| ?	| float3*	| clnm
|idxY0, idxZ0 		| size_t				| OK|
|r_x, r_y, r_z		| float					| OK|
|pos			| std::array<float, 2>			| ?|
|R			| Matrix2D<float>			| ?|
|voxel_mV		| float					| OK|
|iRmaxF			| float 				| OK			| kernel argument
| loop_step               | int | OK

**BackwardModel**
| Variable name |  CPU Data type | CUDA Support |  Alternative Type |  Thesis type  |
| ------------- | ------------- | ------------- | ------------- | ------------- |
|gx, gy, gz 		| float 				| OK  |
|mId, mV		        | MultidimArray<float>	| ?	| float*
| sphMask                | MutlidimArray<int>        | ?    | int *
|usesZernike		| bool					| OK|
|k2, k2i2, r2		| int					| OK|
|kr, ir, jr, rr		| float					| OK|
|idx			        | size_t				| OK|
|vL1, vN, vL2, vM	| IVector				| ?	| int4*		| zshparams
|l1, n, l2, m 		| int 					| OK|
|zsph			| float					| OK|
|clnm 			| std::vector<float> | *float?		| ?	| float3*	| clnm
|idxY0, idxZ0 		| size_t				| OK|
|r_x, r_y, r_z		| float					| OK|
|pos_x, pos_y		| float			| OK |
|R			        | Matrix2D<float>			| ?|
|RmaxDef               | float                      | OK |
|Rmax
|iRmaxF			| float 				| OK			| kernel argument
