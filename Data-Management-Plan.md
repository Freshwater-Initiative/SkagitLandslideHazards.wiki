Taken from  NSF RAPID plan and update
https://github.com/hydroshare/PuertoRicoWaterStudies/wiki/Data-Management-Plan


# Data and Metadata Standards
 
We plan to organize and share the data we assemble within the HydroShare data repository (see plans for archival below). HydroShare makes full use of existing and emerging standards for sharing environmental datasets. All HydroShare resources (i.e, datasets, models, scripts, etc.) are described with metadata that conform to the Dublin Core metadata standard (DCMI, 2012), conform to a data model that is an implementation of the Open Archives Initiative’s Object Reuse and Exchange (OAI-ORE) standard (Lagoze et al., 2008), and are stored on disk and packaged for download using the BagIt hierarchical file packaging specification (Boyko et al., 2012). These standards are well known within the library, information science, and digital archiving communities. HydroShare has also adopted standard file formats for the content files of known resource/data types. For example, HydroShare uses Version 2 of the Observations Data Model (ODM2) for time series data (Horsburgh et al., 2016), the Network Common Data Form (NetCDF) for multidimensional space/time datasets, ESRI shapefiles for vector geospatial data, and the GeoTIFF format for raster datasets. 

# Policies for Data and Research Products
 
The goal of assembling Skagit watershed hydrology and landslide hazard data in HydroShare is to promote collaboration around, sharing, and reuse of these data. As such, all of the data we assemble as a direct result of this project will be publicly, and freely available in HydroShare using a Creative Commons License, where applicable. HydroShare is a data repository and collaboration environment. We anticipate that by curating and sharing Skagit watershed data in HydroShare we will enable users to not only discover and access the original data, but also to create derivative products through collaborative analyses and research that can also be shared within HydroShare.
 
When creating derivative products, HydroShare provides users with the choice to create public or private resources and public or private collaboration groups, accessible only to selected users, within which these activities can take place. Groups of researchers may wish to share data, model instances, or simulation results derived from the Hurricane Maria data within their group before they are published externally. To support this, authentication and access control have been fully integrated within HydroShare, and users can already choose how to share resources with other users or the larger community. Our experience has been that collaborative activities may result in multiple intermediate research products, only some of which may be considered publishable by the researchers. As such, HydroShare has functionality for creating formal, tracked versions of resources. Users can choose the Creative Commons License under which their resources are shared, and HydroShare has already established the facilities required to formally publish data, models, and simulation results, enabling individual researchers to select and publish their results as they see fit. Formally published resources are made immutable and receive a citable digital object identifier (DOI). Access to private resources and private research groups is at the discretion of resource and group owners. Final research results can be made freely and publicly available when they are deemed publication ready by the author. These collaboration capabilities make HydroShare an ideal location for publishing Maria data in a way that they can be cited, reused, and formally linked to derivative products.
 
All HydroShare resources have a landing page the displays the resource’s metadata and contents, including attribution information (i.e., authors and contributors, funding agency credits, etc.) and a formal citation. HydroShare users must agree to a formal publication agreement prior to formally publishing a resource. This agreement was developed in collaboration with the Consortium of Universities for the Advancement of Hydrologic Science, Inc. (CUAHSI) and specifies the terms and conditions under which users can publish resources in HydroShare.
 
# Plans for Archiving Data
 
HydroShare will serve as the archival system for results from this project. Curated research products (e.g., datasets, models, etc.) published in HydroShare are citable for use in peer-reviewed journal articles, conference presentations and proceedings, and other formal publications using a formal digital object identifier (DOI). HydroShare and all of its attendant systems are hosted on fault-tolerant, enterprise-class servers dedicated to the HydroShare system and housed in the Renaissance Computing Institute’s (RENCI’s) managed, climate controlled, UPS-backed information technology facility, ensuring the reliability of the HydroShare system. All source code developed as part of this project will be openly shared in GitHub repositories associated with the HydroShare project.

# Guidelines for metadata management using the CUAHSI Project and HydroShare Resources.
The umbrella discovery location for project resources is at hydroshare/collection resource TBC
<TBD> is the keyword to apply to HydroShare resources.
Hydroshare metadata fields for Owner, Author, Contributor, and Funding will be annually updated to compile a list of project collaborators and related code, data, and 

## Data Archive Deliverables for Data Sharing Agreement Design

Publicly distributed on HydroShare, journals, websites, etc. 

* Jupyter Noteboooks
* Maps
* Data files: ASCII grids and model timeseries (hydrometerology and streamflow) 

Privately distributed/private on HydroShare: 
* energy data (if included in study)
* data owned by tribal governments
