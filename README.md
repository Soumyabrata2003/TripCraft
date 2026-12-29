<div align="center">
<h1 align="center">🧙‍♀️TripCraft🌍: A Benchmark for Spatio-Temporally Fine Grained Travel Planning【ACL'25 (Main)】</h1>

[![ACL 2025](https://img.shields.io/badge/ACL-2025-blue.svg)](https://aclanthology.org/2025.acl-long.834)
[![arXiv](https://img.shields.io/badge/arXiv-2502.20508-b31b1b.svg?logo=arxiv)](https://arxiv.org/abs/2502.20508)


<p align="center">
    <img src="images/fig1.png" width="100%"> <br>
</p>

This is the official implementation of **TripCraft**, a new benchmark for LLM driven personalized travel planning, offering a more realistic, constraint aware framework for itinerary generation.
</div>

## 📢 News

- 2026/04/15: 🔥 [TripTide](https://arxiv.org/abs/2510.21329) (follow-up work) accepted to **ACL 2026 (Findings)**. 
- 2025/05/16: 🎉 Our **TripCraft** has been accepted to the Main Track of **ACL 2025**.

# 🧭 TripCraft Overview

We introduce TripCraft, a spatiotemporally coherent travel planning dataset that integrates real world constraints, including public transit schedules, event availability, diverse attraction categories, and user personas for enhanced personalization. To evaluate LLM generated plans beyond existing binary validation methods, we propose five continuous evaluation metrics, namely Temporal Meal Score, Temporal Attraction Score, Spatial Score, Ordering Score, and Persona Score which assess itinerary quality across multiple dimensions. 

## 🔓 Dataset Access
To get access to our dataset and auxiliary databases, please send a request to AcadGrants@service.microsoft.com and cc to *shreya[at]iitbbs.ac.in*, *abhikjana[at]iitbbs.ac.in*, *gmanish[at]microsoft.com*, *manishg.iitb[at]gmail.com* and *chaudhurisoumyabrata[at]gmail.com*.

**Note:**
```bash
The requesting third party can:

1. Download and use these deliverables for both research and commercial purposes,
2. Modify them as desired, but include a citation to our work and include this README, and
3. Use them internally only, without redistributing them to any other organization.
```

## 🐍 Setup Environment
Ensure that minconda/anaconda is installed in your system beforehand.
1. Check whether conda is installed using:
```bash
conda --version
```
2. Emulate Tripcraft's conda environment and install dependencies:
```bash
conda env create -f tpct_env.yml -n tripcraft
conda activate
```

2. Download the database folder and unzip it to the `TripCraft` directory (i.e., `your/path/to/TripCraft`).

## 🚀 Running
TripCraft offers experimentation in two settings: w/o parameter information and with parameter information mode. Change the run.sh file accordingly for both the settings.
Please refer to the paper for more details.

```bash
bash run.sh
```
*Note:* All Experiments were run on a single NVIDIA L40 GPU setup.

## 🛠️ Postprocess

We leverage GPT-4o to convert natural language output plans into structured JSON representations, following TravelPlanner's postprocessing [scripts](https://github.com/OSU-NLP-Group/TravelPlanner?tab=readme-ov-file#postprocess). We also perform consistency checks to ensure that the corresponding elements of the natural language plan were mapped properly to their JSON fields, thereby minimizing the mismatch introduced by LLM-based postprocessing. We encourage researchers and developers to explore alternative LLMs or prompt engineering strategies to further enhance the robustness and accuracy of the plan-to-JSON conversion process.

It is essential to note that the output at this stage is expected to match the format provided in [sample_evaluation_format](https://github.com/Soumyabrata2003/TripCraft/blob/main/postprocess/sample_evaluation_format.jsonl), prior to evaluation.

<a name="testing"></a>
## ⚡ Evaluation

### ♾️ Qualitative Metrics (Continuous)
```sh
cd evaluation
python qualitative_metrics.py --gen_file <generated_output_jsonl_file> --anno_file <annotation_jsonl_file>
```
### 📊 Feasibility Metrics (Discrete)

```sh
# set_type: 3d/5d/7d
cd evaluation
python eval.py --set_type <SET_TYPE> --evaluation_file_path <EVALUATION_FILE_PATH>
```

<a name="bibtex"></a>
## 📌 BibTeX & Citation

If you use our code in your research or wish to refer to our research paper, please use the following BibTeX entry😁.


```bibtex
@article{chaudhuri2025tripcraft,
  title={Tripcraft: A benchmark for spatio-temporally fine grained travel planning},
  author={Chaudhuri, Soumyabrata and Purkar, Pranav and Raghav, Ritwik and Mallick, Shubhojit and Gupta, Manish and Jana, Abhik and Ghosh, Shreya},
  journal={arXiv preprint arXiv:2502.20508},
  year={2025}
}
```
We also encourage you to check out our follow-up work and cite the following entry if you find it useful:

```bibtex
@article{karmakar2025triptide,
  title={TripTide: A Benchmark for Adaptive Travel Planning under Disruptions},
  author={Karmakar, Priyanshu and Chaudhuri, Soumyabrata and Mallick, Shubhojit and Gupta, Manish and Jana, Abhik and Ghosh, Shreya},
  journal={arXiv preprint arXiv:2510.21329},
  year={2025}
}
```
<a name="acknowledgment"></a>
## 🎗️ Acknowledgement

This repository is partially built based on [TravelPlanner](https://github.com/OSU-NLP-Group/TravelPlanner?tab=readme-ov-file). Sincere thanks to their wonderful work.

Additionally, the annotation of the dataset would not be possible without the collective effort of the following people (in alphabetical order):

```
Ananya Dash, Aniket Rouniyar, Anindya Kartik, Anurag Sahu, Aryaneel Bhaduri, Avinaba Chakraborty, B K Bandana, Biswadeep Chakraborty, Biswajit Polai, Borru Vijay Sai, C Dattasai Aditya Amman, D. Youktasri, Debansi Patnaik, Deepon Halder, Devang Bordoloi, Etcharla Revanth Rao, Gaurav Kumar Jha, Gyanaditya Pattanaik, Harshit Goel, Hiraish Kumar, Jaya Sahithya Vege, Joy Mukhopadhyay, Kavya Dixit, Kommuru Jayasurya, Kunal Nandeshwar, M. Kalyan Ram, Madhav Ramanathan, Mansi Mehta, Meena Kalyani, N M Amlan, Omprakash Rout, P Jayanth Vinay, Piyush Kumar Gupta, Priyambada Acharya, Pujarani Guru, Riddhi Mandal, Rohith Marpina, Rohan Karn, Sadiq Khan, Sagar Bisht, Saumay Tyagi, Sayoni Chakraborty, Snehanshu Pal, Snehal Tripathy, Soham Roy, Soumalya Banik, Soumya Ranjan Nayak, Sourabh Patil, Vaishnavi Kanukuntla, Vishal Raj, Vytla Rakesh Mohan
```


## 👫 Contact
For any question, please file an issue.
