# How to develop conditional compilation fore new components

There are several macros for conditional compilation(CC) feature enablement, and each CC mode(SELECTIVE_BUILD_ANALYZER and SELECTIVE_BUILD) have difference macro definition with the same macro name.

## Important macro in conditional compilation

### 1. SELECTIVE_BUILD_ANALYZER Mode
#### 1.1 OV_CC_DOMAINS
   It defines domains for conditional compilation, in which contains 3 macros to define detail domains(simple scope, switch/cases and factories). The implement code is:
```
    #  define OV_CC_DOMAINS(Module)                                                                     \
       OV_ITT_DOMAIN(OV_PP_CAT(SIMPLE_, Module));  /* Domain for simple scope surrounded by ifdefs */ \
       OV_ITT_DOMAIN(OV_PP_CAT(SWITCH_, Module));  /* Domain for switch/cases */                      \
       OV_ITT_DOMAIN(OV_PP_CAT(FACTORY_, Module)); /* Domain for factories */
```
Notice: macro `OV_PP_CAT` will connect 2 symbols together, and macro `OV_ITT_DOMAIN` is used to declare domain with a given name for ITT profiling. 

#### 1.2 OV_SCOPE
It will leverage `OV_ITT_SCOPED_TASK` to annotate code region until scope exit, which will be profiled whether need to set to be active code region or not, the active code region will generate a macro definition with prefix of “SIMPLE_” in the header file to make it can be built in `SELECTIVE_BUILD` mode, while the inactive code region will be excluded in the following build.
```
    # define OV_SCOPE(Module, region) OV_ITT_SCOPED_TASK(OV_PP_CAT(SIMPLE_, Module), OV_PP_TOSTRING(region));
```

#### 1.3 OV_SWITCH
It is mainly used for template class to verify specified input parameter whether match template parameter types. It will check each template parameter types (Cases)  and return true if is matched or return false if not match any one. If matched, it will be annotated as active code region. The Cases can be defined by macro **OV_CASE**, which is a `case_wrapper` structure to store data type and its value. Most of case, `OV_SWITCH` will combine `OV_CASE` to work together, there is a simple example:
```
   OV_SWITCH(intel_cpu, OneHotExecute, ctx, output_precision.size(),
              OV_CASE(sizeof(uint32_t), uint32_t),
              OV_CASE(sizeof(uint16_t), uint16_t),
              OV_CASE(sizeof(uint8_t), uint8_t))
```

And there is another macro named **OV_CASE2**, which can support 2 pairs of type and value.

#### 1.4 MATCHER_SCOPE
It defines a string to represent the matcher name in this region.
```
    # define MATCHER_SCOPE(region)         const std::string matcher_name(OV_PP_TOSTRING(region))
```

#### 1.5 RUN_ON_FUNCTION_SCOPE and RUN_ON_MODEL_SCOPE
They are very similar except for different region suffix, one is run on function, another is run on model. Both them leverage OV_SCOPE with ov_pass as its module name.
```
    # define RUN_ON_FUNCTION_SCOPE(region) OV_SCOPE(ov_pass, OV_PP_CAT(region, _run_on_function))
    # define RUN_ON_MODEL_SCOPE(region)    OV_SCOPE(ov_pass, OV_PP_CAT(region, _run_on_model))
```


### 2. SELECTIVE_BUILD Mode

#### 2.1 OV_CC_DOMAINS
It is empty in this mode.

#### 2.2 OV_CC_SCOPE_IS_ENABLED
It checks whether the condition is true or false, it always is embedded in OV_SCOPE or MATCHER_SCOPE to decide whether the following code region need be removed from binaries.

#### 2.3 OV_SCOPE
It will check whether the region in this module is active or inactive code by the macros of header file generated in analyzed mode. The generated macros name format is <module>_<region>, in which module name is passed by the parameters of OV_SCOPE. 
```
    # define OV_SCOPE(Module, region)                                                   \
        for (bool ovCCScopeIsEnabled = OV_PP_IS_ENABLED(OV_PP_CAT3(Module, _, region)); ovCCScopeIsEnabled;  ovCCScopeIsEnabled = false)
```

#### 2.4 OV_SWITCH
It will decide whether the template class parameter match operation need be removed from final binaries. If in analyzed mode, the match operation is false, the code will be excluded in SELECTIVE_BUILD Mode.

#### 2.5 OV_CASE and OV_CASE2
They are used with OV_SWITCH to provide match cases.

#### 2.6 MATCHER_SCOPE
It defines a string to represent the matcher name in this region, and then decide whether the code region is inactivated and removed from binaries, according to the OV_SCOPE result in analyzed mode.
```
    # define MATCHER_SCOPE(region)                                        \
        const std::string matcher_name(OV_PP_TOSTRING(region));          \
        if (OV_CC_SCOPE_IS_ENABLED(OV_PP_CAT3(ov_pass, _, region)) == 0) \
        return
```

#### 2.7 RUN_ON_FUNCTION_SCOPE and RUN_ON_MODEL_SCOPE
They are very similar, and functionality is same with MATCHER_SCOPE plus throw error.

### 3. Non Conditional Compilation

#### 3.1 OV_CC_DOMAINS
It is empty in this mode

#### 3.2 OV_SCOPE
It is empty in this mode

#### 3.3 OV_SCOPE and OV_CASE
They will do match operation without itt scope task.

#### 3.4 MATCHER_SCOPE
It is empty.

#### 3.5 RUN_ON_FUNCTION_SCOPE and RUN_ON_MODEL_SCOPE
They are empty.




## Develop Conditional complication for a new component or domain

### 1. Analyze which code region need conditional complication and figure out requirement for conditional complication.

### 2. Create itt.hpp file in the target component directory, in which you need define some particular macro needed by conditional compilation if existed macro cannot meet requirement. An example [itt.hpp](https://github.com/openvinotoolkit/openvino/blob/master/src/common/transformations/src/itt.hpp).

#### 2.1 Add macro into itt.hpp to define CC domain
```
    #include <openvino/cc/selective_build.h>
    #include <openvino/itt.hpp>
    #include <openvino/cc/ngraph/itt.hpp>

    namespace ov{
    namespace <your_component> {
    namespace itt {
    namespace domains {
        OV_ITT_DOMAIN(your_domain_name);
    }
    }
    }
    }

    OV_CC_DOMAINS(your_domain_name);
```

#### 2.2 Define new macro according to the actual requirement by target component
The same macro should be defined in the 3 modes separately, below is an example:
```
    #if defined(SELECTIVE_BUILD_ANALYZER)

    #define MY_SCOPE(region) OV_SCOPE(my_op, region)

    #elif defined(SELECTIVE_BUILD)

    #define MY_SCOPE(region) MATCHER_SCOPE_(my_op, region)

    #else

    #define MY_SCOPE(region)

    #endif
```

#### 2.3 Apply the CC macro into your code region the need conditional compilation.
An example:
```
    shared_ptr<ov::Node> ov::op::internal::AUGRUCell::clone_with_new_inputs(const OutputVector& new_args) const {
        My_SCOPE(internal_AUGRUCell_clone_with_new_inputs);
        check_new_args_count(this, new_args);
        return make_shared<AUGRUCell>(new_args.at(0),
                                  new_args.at(1),
                                  new_args.at(2),
                                  new_args.at(3),
                                  new_args.at(4),
                                  new_args.at(5),
                                  get_hidden_size());
    }
```
Then code region in ov::op::internal::AUGRUCell::clone_with_new_inputs() is implement conditional compilation. If in the SELECTIVE_BUILD_ANALYZER mode it was not called, then in SELECTIVE_BUILD Mode, the code region in this function will be stripped out. 



## How to verify the new conditional compilation feature

### 1.1 Build OpenVINO in SELECTIVE_BUILD_ANALYZER mode
```
    cmake \
            -DCMAKE_BUILD_TYPE=Release \
            -DENABLE_PROFILING_ITT=ON \
            -DSELECTIVE_BUILD=COLLECT \
            ..
    make -j12
```

### 1.2 Generate and collect analyzed data
```
    dir=`pwd`
    cd build-x86_64/thirdparty/itt_collector
    make
    cd $dir
    mkdir -p $dir/cc_data
    cd $dir/bin/intel64/Release
    python3.8 ../../../thirdparty/itt_collector/runtool/sea_runtool.py --bindir $OPENVINO_HOME/bin/intel64/Release -o  <cc_data_dir>/data ! ./benchmark_app -niter 1 -nireq 1 -m <your_model.xml> -d CPU
    cd $dir
```

### 1.3 Build OpenVINO in SELECTIVE_BUILD mode
```
    cmake \
            -DCMAKE_BUILD_TYPE=Release \
            -DENABLE_LTO=ON \
            -DSELECTIVE_BUILD=ON \
            -DSELECTIVE_BUILD_STAT=$OPENVINO_HOME/cc_data/*.csv \
            -DENABLE_PROFILING_ITT=OFF 
            ..
    make -j8
```
Note: It will benefit more if build OpenVINO static library with conditional complication, you can add option of `-DBUILD_SHARED_LIBS=OFF`.

### 1.4 Run test samples built in SELECTIVE_BUILD and check whether there will be any error reported.
```
    ./benchmark_app -m <your_model.xml> -d CPU
``` 

### 1.5 Check the binaries size benefit. 
Get the binaries size and compare with master branch result(need do as step 1~4), if the binaries is smaller than master – in general 100~600KB per different component – then the result should be ok.
