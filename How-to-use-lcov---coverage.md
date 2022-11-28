# Build openvino with coverage enabled

  `-DENABLE_COVERAGE=ON`

# Run your test sample

   `./benchmark_app -m <model> -t 5 -d CPU`

# Collect lcov information
   
   `cd build/src`
   `lcov --capture --directory . -o output.info`

# Generate html

   `genhtml output.info --output $your_dir`
   `xdg-open $your_dir/index.html`