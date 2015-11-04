### Testing computers at NeuroPoly

List of stations where SCT is installed:
  - **pass**: OSX Mountain Lion, user installation: sct/sct33
  - **monk**: OSX Mountain Lion, user installation: sct/sct33
  - **ferguson**: Debian, user installation: sct/sct333; dev installation: neuropoly/___
### Testing datasets
  - sct_testing_small on bitbucket

#### Light data

Light testing data to use for Travis, users and developers.
~~~~
git clone https://github.com/neuropoly/sct_testing_data.git
~~~~
Environment variable: **SCT_TESTING_DATA_DIR**

#### Large dataset

~~~~
data_shared/sct_testing
~~~~

#### status for testing

used in sct_testing:
~~~
status=0 --> pass
status=200 --> file or folder does not exist in testing data
status=256,512,... --> crash
status=99 --> integrity
~~~

#### TODO

sct_register_to_template
  - data with labels 2-9, 2-10, 3-11, 2-5-9, 2-5-10, 2-20

sct_straighten_spinalcord
  - data with various FOV (e.g. Falk)
  - data with different curvature
