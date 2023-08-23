## Allen SDK
- [install guide](https://allensdk.readthedocs.io/en/latest/install.html)
- [main repo](https://github.com/AllenInstitute/AllenSDK)
- [Docs](https://allensdk.readthedocs.io/en/latest/)
  - Visual coding - neuropixels: Ephys experiment where animals were passively watching. [summary and tutorial links](https://allensdk.readthedocs.io/en/latest/visual_coding_neuropixels.html)
  - Visual behavior - neuropixels: Ephys experiment where animals were performing a task. [summary and tutorial links](https://allensdk.readthedocs.io/en/latest/visual_behavior_neuropixels.html)
- [legacy example nbs](https://allensdk.readthedocs.io/en/latest/examples.html)
- [data access tutorial](https://allensdk.readthedocs.io/en/latest/_static/examples/nb/ecephys_data_access.html)

## Resources
- [Blog post about Allen data and use of Xarray](https://xarray.dev/blog/xarray-for-neurophysiology)
- GitHub > AllenNeuralDynamics/[aind-ephys-utils](https://github.com/AllenNeuralDynamics/aind-ephys-utils). This is mentioned in the blog post above as their in-progress work to create more ephys software tools
- Very [high level summary of visual coding efforts](https://portal.brain-map.org/explore/circuits/visual-coding-neuropixels)
- [2022 summer workshop materials](https://github.com/AllenInstitute/swdb_2022/tree/main)
- [Community forum](https://community.brain-map.org/)

## Data
- [Registry of Open Data on AWS - Allen Brain Observatory - Visual Coding AWS Public Data Set](https://registry.opendata.aws/allen-brain-observatory/)

## Notebooks of interest (in progress)
- https://allensdk.readthedocs.io/en/latest/_static/examples/nb/ecephys_session.html
- TODO: Look up how this works: from allensdk.brain_observatory.ecephys.visualization import raster_plot
- https://allensdk.readthedocs.io/en/latest/_static/examples/nb/ecephys_quickstart.html

## Other
- They are using Zarr storage for their [exa-spim data](https://youtu.be/KKJ4Z25y9SU?t=727) (2 GB/s)
![image](https://github.com/holoviz-topics/neuro/assets/6613202/23500e13-646b-45c9-ac0c-40450e9470c9)
