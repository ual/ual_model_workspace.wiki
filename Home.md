## Template-based UrbanSim model components

UrbanSim models are made up of sequences of steps, each of which captures a single dynamic: home price prediction, household moves, etc. These steps fit together to produce detailed forecasts. 

We're developing a template-based approach to make it easier to build and manage these model steps. One part of the project is [urbansim_templates](https://github.com/UDST/urbansim_templates), a library of python classes for abstract categories of steps: OLS models, binary logit models, multinomial logit models with sampling of alternatives, etc. 

Another part of the project is this repository. The goal is to build out a set of notebooks that 







The goal of this project is to develop modular components that fit together 



## Resources

- Basic demo of templates: [Initialization-demo.ipynb](https://github.com/ual/urbansim_parcel_bayarea/blob/docs-and-reorg/general-notebooks/Initialization-demo.ipynb)

- UrbanSim Templates API documentation: in the [docstrings](https://github.com/UDST/urbansim_templates/tree/master/urbansim_templates)

- Project outline and tasks: [Google Doc](https://docs.google.com/document/d/1vMnY06-UJwfLWceb9dGmi_C1CWEAmb05gdf8ygnuJeQ/edit) (will migrate to this wiki)

- [Git workflows and tips](https://github.com/ual/urbansim_parcel_bayarea/wiki/Git-workflows-and-tips)

- Working paper about UrbanSim Templates