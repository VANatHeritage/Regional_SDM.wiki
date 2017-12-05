## Prior to running

Download the contents of this repository (from branch "dev") to your computer. Better yet, clone the repository to your computer, and then make sure to checkout the `dev` branch (`git checkout dev`).

## Set up folder structure

If possible, set up a folder structure for your modeling project as below, so you can make as few changes as possible to the modelling scripts. (Note that there currently additional sub-folders found in "databases", "env_vars", and "other_spatial" which you may need to manually change in user_run_SDM.R, within the big "run_SDM()" call beginning around line 50.).

**Folder structure**

- [*project_folder*]
   - databases
   - env_vars
   - inputs
      - background
      - species
         - [*model_species*]
            - background
            - point_data
            - polygon_data
            - scripts
   - other_spatial
   - outputs
      - [*model_species*]
         - grids
         - metadata
         - rdata

## Running a model

**Step 1**: Download latest scripts

Open up the file **user_run_SDM.R** in from your local copy of the repository. Once you have the folder structure set up as above for the model species, edit the ***project_folder*** and ***model_species*** values. You will need to have created the ***model_species*** sub-folders prior to running the script, and placed the species polygon shapefile in the `[project_folder]/inputs/species/[model_species]/polygon_data` folder.

```
project_folder <- "D:/SDM/project/"
model_species <- "spcode"
loc_scripts <- paste0(project_folder, "inputs/species/", model_species ,"/scripts")
```

Now edit the path to the **get_scripts.R** script below, which is found in the main repository you downloaded prior to running. This script requires a connection to the internet to download scripts from GitHub.

```
source("C:/git/Regional_SDM/get_scripts.R", local = TRUE)
```

This script (`get_scripts.R`) will download the latest scripts to the species' folder, which are used in the modelling process and will also serve as a record of the exact scripts that were used in the modelling process, and are able to be updated with the same process. If the downloading fails, you'll need to manually copy all the scripts in this repository to the folder indicated in the R console messages.

Now that scripts are downloaded, we need to reset `loc_scripts` to the newly created (or updated) script folder. *Note: `script_store` is output from the previous get_scripts.R process.*

```
loc_scripts <- script_store
```
Finally, remove from R all objects that are not necessary for the model run, and load the function `run_SDM`.

```
rm(list = ls(all.names = TRUE)[!ls(all.names = TRUE) %in% c("project_folder","model_species","loc_scripts")])

setwd(loc_scripts)
source("run_SDM.R")
```

**Step 2**: Run a new model

Now a new full model run can be specified within the `run_SDM` function. 

```
run_SDM(
  begin_step = "1",
  loc_scripts = loc_scripts, 
  loc_spPoly = paste0(project_folder, "inputs/species/", model_species ,"/polygon_data"),
  nm_db_file = paste0(project_folder, "databases/VA_Spp/SDM_VA_Tracking_Modeling.sqlite"),
  loc_bkgPts = paste0(project_folder, "inputs/background/tobacco"), 
  nm_bkgPts = "tobacco_att",
  loc_envVars = paste0(project_folder, "env_vars/Tobacco"),
  loc_otherSpatial = paste0(project_folder, "other_spatial/shp"),
  nm_refBoundaries = "StatesVA",
  nm_studyAreaExtent = "sdmVA_pred_20170131",
  loc_spPts = paste0(project_folder, "inputs/species/", model_species ,"/point_data"),
  loc_RDataOut = paste0(project_folder, "outputs/", model_species ,"/rdata"),
  loc_outRas = paste0(project_folder, "outputs/", model_species ,"/grids"),
  loc_outMetadata = paste0(project_folder, "outputs/", model_species ,"/metadata"),
  model_comments = "A comment stored with the model in the database.",
  metaData_comments = "A comment printed on the metadata sheet.",
  modeller = "Your name",
  add_vars = NULL,
  remove_vars = NULL,
  prompt = FALSE
)
```

In this step, you'll need to just edit the settings you want for this model run. Within the run_SDM() call, you'll likely only need to edit the values for non-path arguments, which include:

- nm_db_file: the name of the SQLITE database for tracking model runs 
- nm_bkgPts: the name of the background points shapefile
- nm_refBoundaries: the name of the reference boundary shapefile
- nm_studyAreaExtent: the name of the study area extent shapefile
- **model_comments**: A comment stored in the internal databse
- **metaData_comments**: A comment printed in the output metadata PDF
- **modeller**: Your name
- **add_vars**: optional list of (non-standard) variables to include
- **remove_vars**: optional list of (standard) variables to exclude
- prompt: Whether to stop execution after each step and ask to continue

Those in **bold** should be checked every model run to make sure they are correctly specified (It's likely the others will be the same for every run in a modelling project).

**Step 2 - alternate**

If you want to run a second model for a species (e.g., with new variables), or continue an already started run, you do not need to specify all of the variables for run_SDM(), and you can use the template code in *Step 2-alt* of **user_run_SDM.R**. You'll still want to run through Step 1 before beginning this process. 

For instance, to start a new model run at step 3, you could use the code:

```
run_SDM(
 begin_step = "3",
 loc_RDataOut = paste0(project_folder, "outputs/", model_species , "/rdata")
)
```

This will reload the most recently used settings for the model run. You can specify any additional settings within this call if you'd like (e.g., `model_comments`, `metadata_comments`, etc). 

It is important to know with this method that if you're starting a run at step 4 or later, you'll need to specify the **model_rdata** argument with the file created during a previous model run. These are found in the folder `[project_folder]/outputs/[model_species]/rdata/` and have the naming pattern `[model_species]_[date]_[time].Rdata`, e.g. "parahera_20170908_091408.Rdata".

Make sure to read the comments in this section, as there are specific instructions depending on what type of arguments you need to specify.