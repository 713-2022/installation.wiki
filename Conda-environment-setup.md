<details>
<summary>
<strong>NB! A note for mac users...</strong>
</summary>

Conda seems to work a bit differently on mac, so everywhere that I mention using the *Anaconda Prompt (Miniconda3)* you just use your normal terminal.

</details>

## Miniconda installation

Install [Miniconda](https://docs.conda.io/en/latest/miniconda.html)

*Note: do no worry about the version of python that you currently have installed on your PC.*\
*Each conda environment will have it's own python installation and will not interact with the system python installation.*

1. Download the latest version for your platform (should be python 3.9)
2. Run the installer...
3. If you are installing on your own PC you can select the *All Users* option

![image](https://user-images.githubusercontent.com/103992975/164035198-7dc2a4bf-5c0b-4e4e-98f3-0371909a6e1d.png)

4. Uncheck the options to add conda stuff to your path since that can mess with existing things.

![image](https://user-images.githubusercontent.com/103992975/164034766-090fea4e-0ba4-41f7-8c17-e2758bc2d0f1.png)

5. Open the *Anaconda Prompt (MiniConda3)* and type `conda --version` to ensure that conda is correctly installed and working.

![image](https://user-images.githubusercontent.com/103992975/164036729-aed04403-f819-4039-b9d6-e1a952ce26e9.png)

6. Make the `conda-forge` channel the highest priority channel by running this command in your *Anaconda Prompt (MiniConda3)*:
```commandline
conda config --add channels conda-forge
```

## Environment creation

1. Create the environment needed for this practical by opening an *Anaconda Prompt (MiniConda3)* window and typing the following command:
```commandline
conda create -n git_env_713 python=3.9 geopandas plotly
```

You should see something like this:

![image](https://user-images.githubusercontent.com/103992975/164037886-87e414f7-794d-4705-a0bb-141f76fd5044.png)

etc...

2. Type `y` and press `Enter` to proceed

![image](https://user-images.githubusercontent.com/103992975/164038068-d4e225ff-7c25-458c-8a68-66d01db689df.png)

This takes a few minutes usually so be patient...

## Test the environment

<details>
<summary>
<strong>A note for mac users...</strong>
</summary>

Because of [this conda issue](https://github.com/conda/conda/issues/9392) you first need to do the following before doing steps 1 to 4:
  1. Open a terminal window
  2. Run these 2 commands: a) `conda activate base` followed by b) `conda deactivate`
  ---

</details>


1. Open an *Anaconda Prompt (MiniConda3)* window and type the following command:
```commandline
conda activate git_env_713
```
2. Then type `python` to enter an interactive python session in this environment
3. Copy and paste this code into the window:
```python
import plotly.express as px
import geopandas as gpd

geo_df = gpd.read_file("https://d2ad6b4ur7yvpq.cloudfront.net/naturalearth-3.3.0/ne_110m_populated_places_simple.geojson")
fig = px.scatter_geo(geo_df,
                    lat=geo_df.geometry.y,
                    lon=geo_df.geometry.x,
                    hover_name="name")
fig.show()
```

Your *Anaconda Prompt (MiniConda3)* window should look like this:

![image](https://user-images.githubusercontent.com/103992975/164040738-71154dd4-00a9-4eed-9b93-a3774bd75de1.png)


4. Press enter and a new browser window should open which looks like this:

![image](https://user-images.githubusercontent.com/103992975/164040904-a2d241b6-c187-4c12-9df7-73f9d038c21b.png)

Note that it isn't a train smash if you don't see that plot. The important thing is for the imports to run successfully, i.e. no errors when running the code snippet


***
That's it! Your environment should be all setup!