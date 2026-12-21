---
permalink: /
title: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
![Lago Calvi](/images/lagocalvi.jpg)

I am an environmental and climate scientist working on the interactions between terrestrial ecosystems and the climate system. I am currently based at the [CMCC Foundation](https://www.cmcc.it/) (Euro-Mediterranean Center on Climate Change).

I hold a PhD in Science and Management of Climate Change from Ca' Foscari University of Venice, supervised by Prof. Davide Zanchettin, with a thesis titled *"Scientific essays on carbon cycle and land-atmosphere interactions with implications for the carbon budget"*. During my PhD I was a visiting student at the Laboratoire des Sciences du Climat et de l'Environnement (LSCE, Paris) and at the Max Planck Institute for Meteorology (MPI-M, Hamburg).

My research focuses on the large-scale biogeochemical and biophysical exchanges of carbon and energy between land ecosystems and the atmosphere, using Earth System Models and simple climate models. In parallel, I work as a Short Term Consultant for The World Bank Group on geospatial analysis of the physical accessibility of health infrastructure and its sensitivity to external shocks such as floods and conflicts.

**Quick links:** [Research](/research/) · [Publications](/publications/) · [Teaching & Code](/portfolio/) · [CV](/cv/)

Research interests
======

- Terrestrial carbon cycle and land–climate feedbacks
- Remaining carbon budget, TCRE and greenhouse-gas emission metrics (GWP*)
- Tropical forests, with a focus on the Amazon carbon sink
- Land-use change and afforestation: biophysical vs. biogeochemical effects
- Earth Observation and open geospatial data for climate-risk and resilience analysis

Recent publications
======

{% assign recent = site.publications | where: "category", "manuscripts" | sort: "date" | reverse %}
{% for post in recent limit: 3 %}
- **[{{ post.title }}]({{ post.url | relative_url }})** <br/> {{ post.authors }} · *{{ post.venue }}* ({{ post.date | date: "%Y" }}) · [Paper]({{ post.paperurl }})
{% endfor %}

See the full list on the [Publications](/publications/) page.

Geospatial applications
======

At The World Bank Group I work on network analysis of health facilities and infrastructure in developing countries, assessing how climate hazards (mainly floods) and conflicts affect physical access to health services. The goal is to support the resilience of infrastructure investments in vulnerable countries. I am particularly interested in how open-source Earth Observation and geospatial data and analytics can support decision making. I also design tutorials and capacity-building material on data-science workflows.

Tools and expertise
======

- **Programming:** Python (numpy, scipy, xarray, pandas, geopandas, rasterio, scikit-learn, MetPy), Bash scripting; basic C++ and R.
- **Climate data:** CMIP6 / Earth System Model output, NetCDF processing with CDO and NCO, HPC clusters.
- **GIS:** QGIS, ArcGIS, GRASS and SAGA GIS.
- **Reproducibility:** Git/GitHub, Conda environments, Jupyter.
- An inter- and multidisciplinary approach to environmental and socio-economic challenges, built across academia (Ca' Foscari, LSCE, MPI-M, CMCC), international organisations (World Bank) and environmental consultancy.
