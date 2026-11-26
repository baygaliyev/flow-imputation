# Spatial flow data imputation

## About this fork

This fork keeps the SI-GCN implementation used for the emission-imputation
experiments described in the INTSYS 2024 paper
[*From GPS Traces to Individual Emission Exposure*](https://doi.org/10.1007/978-3-031-86370-7_5)
and the earlier SEBD 2023 paper
([CEUR Vol. 3478](https://ceur-ws.org/Vol-3478/paper13.pdf)).

The upstream model predicts spatial-interaction flows between geographic units.
For the Pisa experiments it was adapted to vehicular emissions:

- nodes are road intersections rather than spatial grids;
- relations are road segments rather than origin–destination flows;
- the target is CO₂ per metre on a road segment instead of traffic flow;
- intersection features were built from the Pisa road/emission data (26 features
  in the SEBD paper, compared with 3 features in the original SI-GCN setup).

The cleaned Pisa data-preparation notebook is in
[baygaliyev/eide](https://github.com/baygaliyev/eide/blob/main/si_gcn_data_prep.ipynb).
It produces the entity, relation and train/validation/test tables. The
restricted input data are not included here.

No training hyperparameters were changed for these experiments. The archived
run used the unchanged `SI-GCN/settings/gcn_basis.exp`. The archived command
file still contains the upstream dataset path:

```bash
cd SI-GCN/code
python train.py --settings ../settings/gcn_basis.exp --dataset ../data/taxi
```

The only local change found in `code/train.py` was compatibility with newer
TensorFlow/Python (`tensorflow.compat.v1` and `time.process_time()`); the model
and settings files are otherwise unchanged.

**Licence.** The upstream repository does not include a licence file, so this
fork does not relicense the upstream code. The companion `eide` repository is
MIT-licensed; that licence does not apply to this fork.

## Reference

> [Spatial Origin-Destination Flow Imputation Using Graph Convolutional Networks](https://ieeexplore.ieee.org/document/9130943)</br>
> Xin Yao, Yong Gao, Di Zhu, Ed Manley, Jiaoe Wang, Yu Liu, 2020, IEEE Transactions on Intelligent Transportation Systems. DOI: 10.1109/TITS.2020.3003310</br>

### About R-GCN

This program forks Michael Schlichtkrull's repository [RelationPrediction](https://github.com/MichSchli/RelationPrediction), which contains a TensorFlow implementation of R-GCN. Please refer to the following paper: *[Modeling Relational Data with Graph Convolutional Networks](https://arxiv.org/abs/1703.06103). M. Schlichtkrull, T. N. Kipf, P. Bloem, et al. (ArXiv 2017)*
