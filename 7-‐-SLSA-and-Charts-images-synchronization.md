All projects that became SLSA compliant based on the [SLSA guidance](https://docs.google.com/document/d/13iHi5uRE3MSyGPZUqeop3ixqTstDfJi5oIxaJvyLLl8/edit?disco=AAABP76Pn4I) will automatically push their images directly to both DockerHub and Rancher Prime registries. 

It is of the utmost importance that no background processes are trying to sync those DockerHub images back into Rancher Prime, as the digests between the two images may be different, which may result on the Prime image getting overwritten and its cosign signature no longer being discoverable.

The image sync process within Rancher Prime now [only copies missing images](https://github.com/rancher/rancher-prime/pull/122), as to avoid this problem. However, Rancher charts also have a sync process:

---
## Charts regsync Bypass

The `make regsync` process at chart release time will verify each new image and tag added, with `slsactl` at the Prime registry. 

The process will bypass the sync if the image/tag is already cosigned. 

These images/tags are fetched from each newly released Chart from its `values.yaml` file. 

Once the image is defined there, it will no longer be synced to the prime registry from the charts repository. 

`The images with SLSA compliance must sync with the prime registry from the upstream repository.`

More information on SLSA compliance: [SLSA Guidance Doc](https://docs.google.com/document/d/13iHi5uRE3MSyGPZUqeop3ixqTstDfJi5oIxaJvyLLl8/edit?tab=t.0#heading=h.3ume7jittifk)