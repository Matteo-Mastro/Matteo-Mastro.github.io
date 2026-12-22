---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Current position
======
* **Postdoctoral Researcher in Land Modelling**, CMCC Foundation – Euro-Mediterranean Center on Climate Change, Earth System Modelling and Data Assimilation (ESYDA) division ([profile](https://www.cmcc.it/people/mastropierro-matteo))
  * Projects: RESCUE, CONCERTO, CMUG

Education
======
* **PhD in Science and Management of Climate Change**, Ca' Foscari University of Venice (IT), 2020–2025 (defended 24 April 2025)
  * Thesis: [*Three essays on carbon cycle and land-atmosphere interactions*](https://hdl.handle.net/10278/5107733)
  * Supervisor: Prof. Davide Zanchettin
* **Visiting PhD student**, Max Planck Institute for Meteorology (MPI-M), Hamburg (DE), January–July 2024
  * Biophysical effects of a 21st-century afforestation scenario
* **Visiting PhD student**, Laboratoire des Sciences du Climat et de l'Environnement (LSCE), Gif-sur-Yvette (FR), February–September 2022
  * Greenhouse-gas conversion metrics (GWP*) in overshoot scenarios
* **MSc in Environmental Sciences**, University of Milano-Bicocca (IT), 2016–2018, 110/110 cum laude
  * Thesis: *Multivariate analysis of omics data for the development of an untargeted freshwater quality alarm* (Radboud University, NL)
* **BSc in Environmental Sciences**, University of Milano-Bicocca (IT), 2013–2016

Work experience
======
* **Short Term Consultant – GIS Market Access Specialist**, The World Bank Group, 2023–2025
  * Developed the [Health Access Metrics](https://worldbank.github.io/Health-Access-Metrics/README.html) documentation and toolkit
  * Network analysis of health facilities and infrastructure in developing countries
  * Impact of climate hazards (floods) on physical accessibility to health services
  * Tutorials and capacity-building documentation for data-science projects
* **Environmental consultant**, HPC Italy, Milan, December 2018–September 2020
  * Analysis of atmosphere, water and climate data for technical reports
  * Environmental Impact Assessment of offshore Oil & Gas projects
  * Regulatory and spatial-planning analyses for onshore wind farms and linear infrastructure
* **Data analysis research intern**, Radboud University, Nijmegen (NL), March–September 2018
  * Freshwater quality alarm for unreported spills in the Rhine river, in partnership with Rijkswaterstaat

Publications
======
{% assign pubs = site.publications | sort: "date" | reverse %}{% for category in site.publication_category %}{% assign cat_pubs = pubs | where: "category", category[0] %}{% if cat_pubs.size > 0 %}
**{{ category[1].title }}**
<ul>{% for post in cat_pubs %}
  <li>{{ post.citation }}{% if post.paperurl %} <a href="{{ post.paperurl }}">[link]</a>{% endif %}</li>
{% endfor %}</ul>
{% endif %}{% endfor %}

Teaching
======
* Teaching assistant – practical lessons on climate data analysis in Python ([material](/portfolio/))
  * "Atmospheric and Climate Physics" (BSc), Ca' Foscari University of Venice, A.Y. 2024/2025
  * "Geophysics and Cultural Heritage" (MSc), Ca' Foscari University of Venice, A.Y. 2022/2023 and 2023/2024

Skills
======
* **Programming:** Python (numpy, xarray, pandas, scipy, scikit-learn, rasterio, MetPy), Bash, C++
* **Climate and geospatial tools:** CDO, NCO, QGIS, ArcGIS, GRASS and SAGA GIS, MODFLOW
* **Computing:** Linux, HPC clusters, Git, Conda
* **Languages:** Italian (native), English (C1, IELTS Academic 7.5), French (B1)
