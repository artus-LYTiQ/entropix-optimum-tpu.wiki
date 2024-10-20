Welcome to the entropix-optimum-tpu wiki!

This project aims at open-source validating the initial results from xjdr's entropix project. Sadly, the only harware we have are a bunch of preemptible v2 till v4 GCP TPUs via the TRC (which I am very grateful for). So, we have to jump through some hoops to make them useful for us as optimum-tpu officially only supports TPU v5e (as to pallas and Jetstream). 

To install this fork on your v4s, follow the `install-on...sh` script. 

If you want to support me, PRs are always welcome as this is just a side project next to a full-time job. 

PS: I started with vLLM but I found that they have nearly 2k open issues and there are several affecting TPUs. For example, this one: https://github.com/vllm-project/vllm/issues/8582 They state that they want to improve TPU support during Q4, but we have our TPUs only for roughly 3 more weeks, so we cannot wait. 

PPS: A probably better alternative to optimum-tpu would be maxtext but I found it a bit daunting and abandoned it after fighting with the setup for several hours. After having spent now a dozen hours fighting with optimum-tpu, I am not so sure anymore if this was really the right decision. Someone here with maxtext experience?