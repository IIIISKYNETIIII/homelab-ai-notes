# Old Pascal GPUs: llama.cpp numbers and an open-source Rust driver

## llama.cpp on a Tesla P40 (24 GB, sm_61)
- Qwen3-Coder-30B-A3B Q4_K_M: **68 tok/s** decode, vs 18-28 tok/s for a 125B-class model served by another engine. Different models, so this is **not** a quality-equal win.
- A 35B-A3B model in IQ3_XXS: about 33 tok/s without reasoning; on a custom 24-question benchmark: 0.815 [0.74-0.88] vs 0.925 [0.88-0.97] for another model (code 6/12 vs 11/12, summaries 5/12 vs 7/12). Speculative decoding (MTP) gave no gain in that engine (about 9 tok/s) and only works on greedy requests.
- Pitfall: repeating the same prompt gives a misleading ~30 tok/s because of caching.

## nvdriver (open-source Rust NVIDIA driver) on two GTX 1070
Full write-up, traces and a boot-time throttle workaround: https://github.com/nvdriver/nvdriver/issues/628

Short version: with PR #358, CUDA works on both GTX 1070 at once (results correct), at boot clocks only (~1970 GFLOPS each vs ~6000 with the stock driver). Loading it once after boot also removes a boot-time throttle on a Founders Edition card for the stock driver.

## Help wanted
- Clock/voltage tables for GP104 (needs VBIOS parsing; risky: wrong voltages can damage a card).
- Which nvdriver init step clears the throttle (bisect with the `bringup=N` parameter).

## Quick benchmark of local servers (custom open-source bench, 41 questions, 1 pass)
A 20B open model on a modest GPU scored 0.863 [0.79-0.90] at 9.9 s/question; the 125B-class engine on the Pascal card scored 0.942 [0.85-1.00] at 16.4 s/question. The intervals overlap, so **the gap is not proven**. The 20B scored 0/4 on summaries because the strict grader penalised date formats. A "looped" 552B adapter was unusable here (needs 48-64 GB Mac or 4x94 GB GPUs, no GGUF).
