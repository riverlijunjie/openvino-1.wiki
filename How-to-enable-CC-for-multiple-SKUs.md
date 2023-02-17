
It doesn't need any code modification on OpenVINO, but need slightly change the steps of CC procedure of https://github.com/openvinotoolkit/openvino/blob/master/docs/dev/conditional_compilation.md  with the help of SDE (Intel Software Development Emulator)  

We can use SDE to emulate different CPUs to generate multiple profiling cvs files for different SKUs similar as below:

```
for cpu in spr adl tgl icl skl; do
    python ../thirdparty/itt_collector/runtool/sea_runtool.py --bindir ${OPENVINO_LIBRARY_DIR} \
-o ${MY_MODEL_RESULT} ! sde -$cpu -- ./benchmark_app -niter 1 -nireq 1 -m ${MY_MODEL}.xml
done
```

SDE can be downloaded from:https://www.intel.com/content/www/us/en/developer/articles/license/pre-release-license-agreement-for-software-development-emulator.html
And no other changes needed.
I have done experiments on Ubuntu 20.04 with CC static build for model: face-reidentification-retail-0095

<html>
<body>
<!--StartFragment-->

  | benchmark size | run on build machine(SKL) | run on SPR
-- | -- | -- | --
original CC steps | 14.98 MB | yes | no
CC steps with SDE | 15.83 MB | yes | yes

<!--EndFragment-->
</body>
</html>

Considered that JIT kernels chosen maybe affected by L2/L3 cache size and cpu core's number, I have a simple method to emulate L2/L3 cache size and cpu core's number

### 1. L2/L3 cache emulation: 
  hack get cache function `unsigned int dnnl::impl::cpu::platform::get_per_core_cache_size(int level)`
 to make it return emulated cache size in CC analyzed stage, the simplest way is to leverage environment variable to pass the emulated cache size, for example:

```
#if defined(SELECTIVE_BUILD_ANALYZER)
    if (level == 2) {
        const char* L2_cache_size = std::getenv("OV_CC_L2_CACHE_SIZE");
        if (L2_cache_size) {
            int size = std::atoi(L2_cache_size);
            if (size > 0) {
                return size;
            }
        }
    } else if (level == 3) {
        const char* L3_cache_size = std::getenv("OV_CC_L3_CACHE_SIZE");
        if (L3_cache_size) {
            int size = std::atoi(L3_cache_size);
            if (size > 0) {
                return size;
            }
        }
    } else if (level == 1) {
        const char* L1_cache_size = std::getenv("OV_CC_L1_CACHE_SIZE");
        if (L1_cache_size) {
            int size = std::atoi(L1_cache_size);
            if (size > 0) {
                return size;
            }
        }
    }
#endif
```

### 2. Core number emulation
   leverage numctl command to control core number
   ```
     numactl -C 0-3
   ```

### 3. Apply SDE to emulate cpu platform
   ```
     sde -spr -- ./benchmark_app -niter 1 -nireq 1 -m ${MY_MODEL}.xml
   ```
 

 Based on above method, I have done some experiments to verify how much effect by cache size and core number:

L2 cache size range: 32KB, 128KB, 256KB, 512KB, 1024KB, 2048KB
L3 cache size range: 1MB, 4MB, 8MB, 16MB, 32MB, 64MB
Core number range: 2, 4,  8, 12
There are about 6x6x4=144 test items for each model, and I choose 3 models for all test items.

 

The test result shows that all conditional compilation scenarios choose the same JIT kernels, it doesn't hit the kernel chosen changes. One of the possible reason is that even L2/L3 cache size and core number will take effect on JIT kernel choose, but it should be a very low probability to hit the different kernels.  Please see below table, we can see that  the JIT kernel number is not big, I'm not sure whether it is normal or CC is not enabled for all JIT kernel creation.

<html>
<body>
<!--StartFragment-->

Models | JIT kerenels
-- | --
bert-large-uncased-whole-word-masking-squad-0001 | DNNL_brgemm_inner_product_fwd_t_avx512_core_bf16_amx_int8DNNL_brgemm_matmul_t_avx512_coreDNNL_jit_uni_softmax_fwd_t_avx512_coreDNNL_x64_jit_uni_reorder_t
mobilenet-v3 | DNNL_brgemm_1x1_convolution_fwd_t_avx512_core_bf16_amx_bf16DNNL_jit_avx512_core_amx_convolution_fwd_tDNNL_x64_jit_uni_reorder_tDNNL_jit_uni_dw_convolution_fwd_t_avx512_core_bf16_bf16DNNL_jit_uni_softmax_fwd_t_avx512_core
face-reidentification-retail-0095 | DNNL_brgemm_1x1_convolution_fwd_t_avx512_core_bf16_amx_bf16DNNL_jit_avx512_core_amx_convolution_fwd_tDNNL_jit_uni_pooling_fwd_t_avx512_core_bf16DNNL_jit_uni_dw_convolution_fwd_t_avx512_core_bf16_bf16DNNL_x64_jit_uni_reorder_tDNNL_brgemm_1x1_convolution_fwd_t_avx512_core_bf16

<!--EndFragment-->
</body>
</html>

### Summary:
    Conditional compilation need firstly to collect profiling information so that exclude all unused code region, e.g. ops, kernels, which required that all included ops/kernels must be ran once at least. For multiple SKUs case, it need all ops/kernels that will be used by any one of SKUs, to be hit one time at least in the profiling data. If the profiling is done in one CPU platform, it is impossible except to adopt emulator. So our solution is:

Leverage [SDE](https://iq.opengenus.org/use-intel-software-development-emulator-sde/) to emulate CPU platform
Adopt a simple patch in OpenVINO to emulate L1/L2/L3 cache size
Apply numactl to control core number
Once the SKUs are decided, we can collect cpu information(CPUID, L1/L2/L3 cache size, core number) and then profile each pair of (CPUID, L1/L2/L3 cache size, core number) to get profiling csv files, and then apply such csv files to generate final CC package. Such work can be done in a single machine.  Below is the command for one cpu information:

```
python3.8 ../../../thirdparty/itt_collector/runtool/sea_runtool.py --bindir $dir/bin/intel64/Debug -o $dir/cc_data/data ! sde -spr -- numactl -C 0-$core_num ./benchmark_app -m $models -d CPU -niter 1
```
