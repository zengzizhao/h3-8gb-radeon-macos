# Logs

Raw console output from the two runs in the main table. Only the list of Vulkan extensions and the repeated `dlopen` messages were removed.

`steps = 5` in the 4-step log is the number of schedule points. The run uses 4 forward passes.

| File | Command options |
|---|---|
| `pi-h3-4-steps.log` | `-s 384,256 -f 49 -r 42 --lora pi_h3_4step_adapter/diffusion_pytorch_model.safetensors` |
| `50-steps-rough-mode-2.log` | `-s 384,256 -f 49 -r 42 --rough-mode 2` |
