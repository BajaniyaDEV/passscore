# 🔐 PassScore

**Measuring password predictability with character-level neural networks**

PassScore reimplements the models from Andrej Karpathy's *makemore* series (videos 1–3) and trains them on **999,154 common passwords** instead of names. A model that predicts the next character well can also say how predictable a whole password is: **the fewer bits of surprise the model has for a password, the weaker it is.**

> Group project for the *Neural Networks & Deep Learning* course at Lambton College, based on Karpathy's [Neural Networks: Zero to Hero](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) series.

---

## 📊 Results

![Loss by model](images/loss_comparison.png)

| Model | Video | Context | Parameters | Train loss | Dev / test loss |
|-------|-------|---------|-----------:|-----------:|----------------:|
| Random guess, ln(95) | – | – | – | 4.554 | 4.554 |
| Bigram, counting | 1 | 1 char | – | – | 3.061 (test) |
| Bigram, neural net | 1 | 1 char | 9,025 | – | 3.073 (test) |
| MLP, 1 hidden layer (200 tanh) | 2 | 3 chars | 26,245 | 2.853 | 2.859 (dev) |
| MLP, 4 layers + BatchNorm | 3 | 3 chars | 147,645 | 2.830 | 2.839 (dev) · 2.838 (test) |
| **MLP, 4 layers, Kaiming init** | 3 | 3 chars | 146,845 | **2.805** | **2.824 (dev) · 2.824 (test)** |

### Password scores (bits of surprise, lower = more predictable)

| Password | Bigram | MLP, 1 layer | MLP, 4 layers |
|----------|-------:|-------------:|--------------:|
| `password` | 37.4 | 28.2 | 23.2 |
| `password123` | 46.9 | 34.0 | 29.5 |
| `iloveyou` | 39.2 | 30.8 | 26.0 |
| `qwerty2024` | 44.2 | 36.9 | 33.0 |
| `Tr0ub4dor&3` | 82.2 | 89.1 | 82.3 |
| `correcthorsebatterystaple` | 107.1 | 102.2 | 96.8 |
| `bN\;ZyE80*_-` (random) | 108.8 | 128.2 | 117.9 |

### Generated passwords

- **Bigram:** `s119`, `1007wan`, `JAartet6`, `14f3544`, `xho5569945`
- **MLP:** `hilan85`, `jabek1`, `foothele68`, `lunce50fore`, `112121383`

---

## 🔍 Key findings

- **Counting and gradient descent learn the same thing.** The bigram neural net (3.073) almost matches the counting model (3.061) and generates nearly the same samples.
- **More context helps most.** Going from 1 to 3 characters of context (bigram → MLP) cut the loss from 3.06 to 2.86, and common passwords now score far lower (`password`: 37.4 → 23.2 bits).
- **Depth helps a little more.** Four hidden layers with Kaiming init reached a dev loss of 2.824.
- **BatchNorm did not help here.** With Kaiming init the network was already well scaled, so BatchNorm gave 2.839 and took about twice as long to train. Its benefit shows mainly in deeper networks or with poor initialization.
- **No overfitting.** Train, dev and test losses are within 0.02 of each other.

---

## ⚠️ Challenges

| Challenge | Solution |
|-----------|----------|
| `.` is a real password character, so it can't be the start/end token | Used `\n` (index 0) as the start/end token |
| One-hot encoding all 7.5M bigram pairs needs ~2.8 GB of memory | Trained the bigram neural net on random minibatches of 4,096 |
| Random init gave a confidently wrong first loss and saturated tanh neurons | Scaled the output weights down and used Kaiming init (gain 5/3) |
| The data was shuffled twice, so some MLP test passwords were in the bigram's training data | One fixed 80/10/10 split (seed 42) for the video 3 models |
| Colab GPU limits and disconnects during long runs | Kept runs to 100k steps; all results also run on CPU |

---

## 🧪 Experiment tracking and saved weights

- **MLflow:** every run in `notebooks/03_batchnorm.ipynb` logs its parameters, the batch loss every 1,000 steps, final train/dev/test loss, training time, plots and weights.
- **Weights and biases:** `models/mlp4_kaiming.pt` and `models/mlp4_batchnorm.pt`, saved with `torch.save`. Each file holds the embeddings, every layer's weights, the BatchNorm running statistics, the vocabulary and the model config.
- **Diagnostics:** activation and gradient histograms and update-to-data ratios are in `plots/`.

---

## 📁 Project structure

```
passscore/
├── notebooks/
│   ├── 01_bigram.ipynb               # video 1: bigram by counting + as a neural net
│   ├── Password_Scorer.ipynb         # video 2: MLP
│   └── 03_batchnorm.ipynb            # video 3: Kaiming init, BatchNorm, diagnostics, MLflow
├── Password_Scorer_labelled.ipynb    # full first version: bigram, MLP, manual backprop check, live checker
├── models/                           # saved weights (.pt)
├── plots/                            # histograms, update ratios, loss curves
├── images/                           # charts for this README
├── requirements.txt
└── LICENSE
```

---

## 🚀 Run it

Open any notebook in [Google Colab](https://colab.research.google.com/) (**File → Open notebook → GitHub**, then paste `BajaniyaDEV/passscore`) and choose **Runtime → Run all**. A T4 GPU is faster, but everything also runs on CPU. The notebooks download the dataset themselves.

To run locally:

```bash
git clone https://github.com/BajaniyaDEV/passscore.git
cd passscore
pip install -r requirements.txt mlflow
jupyter notebook
```

---

## 👥 Team

| Member | Contributions |
|--------|---------------|
| **Bajaniya Dev** | Repository setup, GitHub issues and pull requests, bigram neural network (notebook 01), BatchNorm and MLflow runs (notebook 03), saved weights, results and README |
| **Damilola Ajobiewe** | Data pipeline and tokenization, bigram counting model, MLP, initialization fixes and activation checks, manual backprop check, live password checker |

---

## 🛡️ Ethics and limitations

- Trained only on a **public** list of common passwords used in security research ([SecLists](https://github.com/danielmiessler/SecLists), xato-net top 1M).
- For **defensive and educational use**: helping people avoid predictable passwords.
- **Don't type your real passwords** into any demo.
- The score measures how much a password looks like common passwords. It is not a complete strength meter: it doesn't check breach lists or estimate cracking time, and long passwords collect more bits simply by being long.

---

## 🙏 Acknowledgements

- [Andrej Karpathy, makemore](https://github.com/karpathy/makemore) and the *Neural Networks: Zero to Hero* series
- [SecLists](https://github.com/danielmiessler/SecLists) by Daniel Miessler, for the password dataset

## 📄 License

MIT. See [LICENSE](LICENSE).
