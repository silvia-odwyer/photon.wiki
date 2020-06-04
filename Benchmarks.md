You'll find a selection of benchmarks here, comparing Photon's performance to other libraries such as libvips, ImageMagick, and PIL (Python Imaging Library). 

The benchmarking tool used for benchmarking other libraries is [hyperfine](https://github.com/sharkdp/hyperfine). 
Photon's benchmarking is conducted by executing `cargo bench` in the crate. 
If you'd like to benchmark Photon on your own machine also, just clone this repo, cd into `crate` and execute `cargo bench`. 

## Libvips vs Photon
Inverting a PNG image and saving as a PNG. 
Image used: https://i.imgur.com/Uw3DcVe.png

### Libvips
`Benchmark #1: vips.exe invert input.png output.png`                                                                                                                                                          
  `Time (mean ± σ):     915.1 ms ±  36.0 ms    [User: 6.2 ms, System: 13.1 ms]`                                                                                                                                    
  `Range (min … max):   887.5 ms … 987.2 ms    10 runs`

### Photon
`Benchmarking invert_image: Warming up for 3.0000 s`
`invert_image            time:   **[238.46 ms 244.87 ms 254.62 ms]**`

### Summary
**Photon**: Times: **[238.46 ms 244.87 ms 254.62 ms]**`
**libvips**:  **915.1 ms **±  36.0 ms 