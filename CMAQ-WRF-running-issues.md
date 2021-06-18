**Issues faced while Running WRF and CMAQ on ARGO cluster at GMU**

#Issue 1: CMAQ-DDM & WRF version

We’ve installed CMAQ v5.3.2 at the beginning on cluster. However, it doesn’t have DDM tools in it. After a discussion with Dr. Yongtao (GA tech), we’ve decided to swtitch CMAQ version to v5.2.1. At the same time in order to use file that are supported by CMAQ, we’ve re installed WRF v3.9.1.1 and MCIP v4.3.

Dr. Yongtao’s group found a bug in the CMAQ 5.2 DDM code which is in SOA_DEFN.F and can cause crashes in CMAQ-DDM run. In our set up on Argo cluster after rebuilding CMAQ v5.2.1, I’ve updated existing DDM functions with the fixed DDM functions provided by Dr. Yongtao.

Using fixed files: When you compile your CMAQ, you will have a BLD_XXX folder, in which all the source codes sit there with a Makefile. Replace the original codes with the fixed files, and then recompile (make under the BLD_XXX folder). Before the replacing, better saving your original code in a different name and compare your original codes and the original codes Dr. Yongtao sent, to make sure the original codes are the same.  

