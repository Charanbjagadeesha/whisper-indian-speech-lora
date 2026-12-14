Whisper-Small Fine-Tuning on Indian Speech

I fine-tuned `openai/whisper-small` on Indian speech (`google/fleurs` `hi_in`) using PyTorch, Hugging Face Transformers, and LoRA (`r=16`, `alpha=32` on `q_proj` and `v_proj`) on a Google Colab T4 GPU.

Zero-shot Whisper makes a lot of phonetic mistakes on Indian speech and repeats or hallucinates words when there is background noise. To test how much LoRA helps, I converted 600 train, 120 validation, and 150 test clips to 16 kHz mono and mixed 10 dB pink background noise into half the training clips and a noisy copy of the test set.

Only 1.77M parameters (0.73% of the model) were trained across 2 epochs.

Test Results (150 Clips)
- Clean audio: WER dropped from 72.80% to 59.39% (CER: 40.64% to 30.02%)
- 10 dB noisy audio: WER dropped from 77.39% to 66.22% (CER: 45.30% to 34.48%)

![Benchmark Comparison](benchmark_comparison.png)
![Clean vs Noisy Spectrogram](clean_vs_noisy_spectrogram.png)
