# Kawasaki Disease IVIG Resistance Prediction Portal (`clin-ml/kd`)

Interactive bilingual (English / 中文) model evaluation workbench and online clinical risk calculator accompanying:

> **Transparent logistic regression matches 113 machine-learning pipelines for predicting intravenous immunoglobulin resistance in children with Kawasaki disease: development, temporal validation, and calibration updating**  
> Jiyu Chen, Jieqin Min, Lunlun Dong, Shunkai Chen, Zhi Fu, Rou Xiao, Tiesong Zhang\*, Li Li\*

## Live URLs (GitHub Pages)
- **Overview**: https://clin-ml.github.io/kd/
- **Model Evaluation Workbench (9 Tabs)**: https://clin-ml.github.io/kd/eval/
- **Clinical Risk Calculator**: https://clin-ml.github.io/kd/predict/
- **Analysis & Modelling Code**: Available from the corresponding authors upon reasonable academic request.

## Key Features
- **Zero-Backend Static Architecture**: Pure HTML5 + Clinical CSS v2 + Vanilla JS + localized Apache ECharts v5 (`static/echarts.min.js`) — runs entirely client-side with zero server transmission of user inputs.
- **Exact Client-Side Inference**: Implements the locked ten-predictor Firth logistic model (**LR10**, with `log(1 + x)` transforms; numerical agreement `< 10⁻¹⁵` vs Python), secondary sensitivity variants (**LR9** pathogen-free, **LR7** parsimonious), and classic Japanese scores (**Kobayashi**, **Egami**, **Sano**) with side-by-side 6-model comparison.
- **Comprehensive Model Auditing (`data/*.json`)**: 1,334-patient temporal cohort summaries (training 2018–2022 `n = 810`; temporal validation 2023–2026 `n = 524`), 114-pipeline nested CV & Pareto frontier benchmark, calibration drift & 2023 intercept updating, decision-curve analysis, SHAP attributions, and all 10 manuscript figures (`Fig. 1–5` & `Fig. S1–S5`).
- **Privacy Guarantee**: Contains **zero individual patient records or identifiers**. Built-in quick-load examples (`data/demo_cases.json`) are three fully synthetic teaching cases.

## Contact
- First author / portal maintainer: Jiyu Chen (`chenjiyu1994@hotmail.com`)
- Corresponding authors: Tiesong Zhang (`zts68420@sina.com`), Li Li (`lili10@kmmu.edu.cn`)

> **Disclaimer**: For medical research and academic peer-review demonstration only; must not replace clinical judgement or standard Kawasaki disease management.
