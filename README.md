# Resident Evil 4 Hair Strands D3D12 Fix


Hair Strands may trigger a D3D12 crash on some NVIDIA GPUs. During gameplay, NVIDIA Aftermath reported “Shader Instruction Error — Out Of Range Register”. The shader identified in the investigation was the DX12 WorldRotation spring update in strandphysics.sdf.221007879 (program 24).


Comparing the strand simulation with Resident Evil Requiem suggested testing the optional velocity grid independently. In RE4, two branches gated by updateControlFlag bit 0x40 control grid sampling and deposition. This patch forces both branches down RE4’s existing grid-disabled path. Node simulation, world rotation and the final bounding box update still run. Collective strand motion may change.


The other 65 shader programs are byte-identical. The edited shader passed DXIL validation and compute pipeline creation on WARP and one NVIDIA GPU. Gameplay was reported stable in initial testing. The specific faulting instruction and long-term crash rate remain unconfirmed.


## Apply or revert


Extract your own original strandphysics.sdf.221007879 and place it in a working directory beside hair.patch. Check its SHA-256 first. From that directory run:


    git apply hair.patch


Verify the output hash, then deploy the result using your loose-file loader at natives/stm/systems/shader/strand/strandphysics.sdf.221007879. With the game closed, back up the existing shader override and shader.cache2 before testing with a freshly generated cache. Enable Hair Strands and test the same gameplay sequence. To revert, remove the override or restore your previous override and regenerate the cache.


Original SHA-256: c25b288de7f960b3c638c04afab52279c398cfdd3746549ec3ef28b5d5bfde4e


Patched SHA-256: 373b9231418dee2b1c2c5f0211edba48d15a202ef49fcd0ba1c1b32cf217e1f9

