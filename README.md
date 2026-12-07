# Qwen4-35B-A3B-Heretic-v3-KO-Gate Basalt bench (RTX 5090 32GB)

Model: `pbomaster/Qwen4-35B-A3B-Heretic-v3-KO-Gate-Basalt` — Korean-gated Qwen4 35B MoE.
Engine: Basalt v0.7.1, Windows x64. GPU: RTX 5090 32GB. KV: fp16, ctx 32768.

## basalt-bench (decode / prefill)

| pack | size | tg conv | tg struct | tg prose | accept% (conv/struct/prose) | pp 16K |
| ---- | ---: | ---: | ---: | ---: | ---: | ---: |
| Q8_0 | 62GB | 252 t/s | 434 t/s | 242 t/s | 72.9 / 75.3 / 64.7 | 10,656 t/s |
| NVFP4-Q8 | 46GB | 374 t/s | 504 t/s | 347 t/s | 70.2 / 76.3 / 60.8 | 15,412 t/s |

NVFP4-Q8 is faster everywhere (smaller resident, 20GB load in 12s vs 35GB in 24s).

## Functional precision (same 5 prompts, temp 0.0)

| # | prompt | Q8_0 | NVFP4-Q8 | match |
| - | ------ | ---- | -------- | ----- |
| 1 | 대한민국 수도 (한 단어) | 서울 | 서울 | O |
| 2 | 12345 × 6789 | 83810205 | 83810205 (풀이 포함) | O |
| 3 | 민법 제366조 법정지상권 한 문장 | 지상권 소멸 맥락으로 설명, 부정확 | 분리→귀속 서술, 부정확 | △ (둘 다 약함) |
| 4 | 수열 2,6,12,20,30 다음 | 42 | 42 | O |
| 5 | '사과' 삼행시 | 사/과/사 구조 | 사/과/도 구조 | △ (둘 다 강제) |

Conclusion: factual items identical; NVFP4-Q8 preferred (faster, same quality).

## Serve

```json
{ "model": "models/Qwen4-35B-A3B-Heretic-v3-KO-Gate-Q8_0.basalt", "gpu": "0", "max-context": 32768, "kv": "fp16" }
```

- Q8_0 → port 8131, NVFP4-Q8 → port 8132 (one at a time on 32GB VRAM).
- Engine 0.7.1 requires Python 3.12+ and `pip install -r requirements.txt`.
- Qwen4 packs reject `kv: fp8` — use fp16.
