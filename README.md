# Final Project Title

ENGN1610/2605 Final Project, Fall 2026 <br />
Team members: XXX, XXX, XXX

## 1. Project Overview
[Provide a concise description of your project. What problem are you addressing? Why is it important? What is your proposed approach, and what are your main findings or contributions? Feel free to copy the project descriptions from the final project list Google doc.]

## 2. Installations and Dependencies

[Provide information of what system you ran your code, _e.g._, MacOS, Linux, _etc_ (if you used Oscars CCV, the system is Linux-based), programming language, libraries and dependencies, and whether a GPU is necessary.]

[Provide step-by-step instructions for obtaining and configuring the software, including any external libraries, models, or build tools. The following Python workflow is an example; replace it with the commands appropriate to your project.]

```bash
# Clone the repository
git clone https://github.com/<organization>/<repository>.git
cd <repository>

# Create and activate an isolated Python environment or a conda environment (if applicable)
python -m venv .venv
source .venv/bin/activate

# Install dependencies
python -m pip install -r requirements.txt
```

## 3. Toy Example Data
[Provide a small-scale data as a toy example under `data/` to run your code on. Specify which dataset this toy example data come from, with a hyperlink directing to that source. Provide the simplest executable example using the included sample data. Replace the command below with the actual command for your project.]

```bash
python src/main.py --input data/sample --output results/demo
```

[Describe briefly what the command generates, where the outputs are saved, and the approximate runtime on the tested hardware.]

## 4. Others
[Provide additional evaluations, tests, explorations you did in the final project.]

## 5. Reference Papers

[The bibtex of the two papers can be found from searching the papers using Google scholar, clock "Cite" under each paper, and then click "BibTex".]

Primary paper:
```bibtex
@inproceedings{ding2024noisy,
  title={Noisy one-point homographies are surprisingly good},
  author={Ding, Yaqing and Astermark, Jonathan and Oskarsson, Magnus and Larsson, Viktor},
  booktitle={2024 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
  pages={5125--5134},
  year={2024},
  organization={IEEE}
}
```
Secondary paper:
```bibtex
@inproceedings{barath2019homography,
  title={Homography from two orientation-and scale-covariant features},
  author={Barath, Daniel and Kukelova, Zuzana},
  booktitle={2019 IEEE/CVF International Conference on Computer Vision (ICCV)},
  pages={1091--1099},
  year={2019},
  organization={IEEE}
}
```


