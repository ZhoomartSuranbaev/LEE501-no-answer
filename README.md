# No Answer Is Not a Wrong Answer: code, labels and answers

Material for a student paper on two published evaluations of GPT-3.5 on Turkic languages.
Zhoomart Suranbaev, Kyrgyz-Turkish Manas University, course LEE-501, December 2026.

## Files

| File | Content |
|---|---|
| `paper_numbers.ipynb` | Calculates our numbers, Tables III to VII and Fig. 1. The results are saved in the file. Numbers from other studies are cited in the paper |
| `experiment_qwen3.ipynb` | Asks Qwen3-4B both questions about 204 Kyrgyz and 204 Turkish sentences |
| `qwen3_answers.csv` | The answers of Qwen3-4B from this experiment |
| `labels_first.csv` | 108 GPT-3.5 answers from 2024 that name no topic, with the author's reason for each |
| `labels_second.csv` | 40 of these answers with the label of a second person |

Reasons: `language` (the language is not understood), `not_news` (the text is not news), `not_in_list` (another topic is named), `unclear` (too little information), `named` (the topic is named, but in Turkish), `other`.

## How to run

1. Open `paper_numbers.ipynb` in Google Colab and upload `qwen3_answers.csv` next to it.
2. Choose Runtime → Run all. It takes two or three minutes and needs no GPU.
3. `experiment_qwen3.ipynb` needs a GPU (T4 is enough) and 10 to 20 minutes.

## Sources and licences

- Sentences: SIB-200 dataset, CC BY-SA 4.0. The sentences in the CSV files keep this licence.
- GPT-3.5 and GPT-4 answers from 2024: https://github.com/dadelani/sib-200, Apache 2.0.
- GPT-3.5 and GPT-4o answers from 2025: https://github.com/McGill-NLP/mSTEB. That repository has no licence file, so its files are not copied here. The notebook downloads them from the original place.
- Model of the experiment: https://huggingface.co/Qwen/Qwen3-4B, Apache 2.0.

## Labels and experiment

The author made the labels in `labels_first.csv` and ran the experiment. A second person made the labels in `labels_second.csv`.
