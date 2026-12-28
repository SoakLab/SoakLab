# SoakLab

Open software that makes **Tenstorrent cards work on Windows**: the driver, a math library, and Windows ports of Tenstorrent's own tools.

"Soak" is for the soak test, the long test that finds hidden faults. We think fast computing should be open to everyone, so everything below is free and open source.

## Start here

1. Install the driver: [tt-wind](https://github.com/SoakLab/tt-wind)
2. Pick what you need:

| You want to | Use |
|---|---|
| Speed up NumPy, SciPy, R, C or Fortran programs with large matrices | [tt-winblas](https://github.com/SoakLab/tt-winblas), BLAS and LAPACK on the card |
| Run PyTorch, JAX or ONNX models | [tt-forge](https://github.com/SoakLab/tt-forge) |
| Write your own programs for the card in Python | [TT-NN](https://github.com/SoakLab/tt-metal) or [tt-lang](https://github.com/SoakLab/tt-lang) |
| Look inside the card and find faults | [tt-exalens](https://github.com/SoakLab/tt-exalens) |

## What they are built on

These come with the tools above, so most people do not install them. They are Windows ports too, and useful if you write your own tools for the card.

| Part | What it does |
|---|---|
| [tt-umd](https://github.com/SoakLab/tt-umd) | Talks to the driver. Every tool in the table above reaches the card through it |
| [tt-mlir](https://github.com/SoakLab/tt-mlir) | The compiler inside tt-forge |

**[Which parts you need](https://github.com/SoakLab/tt-wind/blob/p100-p150/docs/which.md)** has all of this in detail: the files to get, what stands on what, and the versions that fit together.

Tested on Windows 11 with one Blackhole p150a card. If you have a p100 or p150b, we would like to hear how it goes.

## Questions and problems

Please open an issue in the repository it is about, in English or Korean.

SoakLab is a community project. It is not made or supported by Tenstorrent.

---

**한국어:** Tenstorrent 카드를 윈도우에서 쓸 수 있게 하는 공개 소프트웨어를 만듭니다. [드라이버](https://github.com/SoakLab/tt-wind/blob/p100-p150/README.ko.md)부터 설치하고, 첫 번째 표에서 필요한 것을 고르세요. 두 번째 표의 tt-umd(드라이버와 이야기하는 부분)와 tt-mlir(컴파일러)는 그 도구들의 바탕이 되는 것입니다. 자세한 것은 [무엇이 필요한가요](https://github.com/SoakLab/tt-wind/blob/p100-p150/docs/which.ko.md)에 있습니다. 저장소마다 한국어 안내가 있습니다. 묻고 싶은 것이나 문제는 해당 저장소의 이슈에 남겨 주세요.
