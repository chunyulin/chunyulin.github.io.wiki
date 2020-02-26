* First, see the [official manual for Twnia-2](https://www.twcc.ai/doc?page=hpc_cli) for a reference.
* See your jobs "squeue -u p00lcy01'"

### OpenACC
* Load the PGI compiler module: `module load pgi/2020`
* Show the GPU information : `pgaccelinfo`
* Compile the code with : `pgcc -acc <your code>` 
* Submission script:

### Ref:
* [Tutorial from NVidia](https://devblogs.nvidia.com/openacc-example-part-1/)
* [Example code from NVidia](https://github.com/NVIDIA-developer-blog/code-samples)