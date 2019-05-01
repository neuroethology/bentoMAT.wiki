Neural data is loaded by the function `unpackCaData`, called by `unpackExperiment` when data is first loaded.
It can load the following data formats:

* **.mat files of output from [CNMF-E](https://github.com/zhoupc/CNMF_E)**- Bento will check the following:
    * If the file contains a variable `neuron` created by CNMF-E, Bento will load `neuron.C_raw`.
    * Otherwise, if the file contains only one variable (eg `neuron_ds`) Bento will load `(struct).C_raw` if it exists.
* **other `.mat` files**- if the file contains a single matrix, Bento will load that matrix and assume each row is one neuron.
* ** `.csv` files**- Bento will assume the first column contains time information, and the 5th column is a fiberphotometry trace.
    * this is the Anderson lab format for some fiberphotometry data, but may not be broadly used.

`unpackCaData` returns two arguments: `rast` is a neuron-by-time matrix of activity, and `time` is a vector of time stamps for each frame (if left empty, Bento uses the sampling rate specified in the [Experiment Manager](https://github.com/annkennedy/bento/wiki/Creating-Your-First-Experiment).)

User contribution of code for other data formats is welcome, contact <a class="u-email" href="mailto:&#x6b;&#x65;&#x6e;&#x6e;&#x65;&#x64;&#x79;&#x61;&#x40;&#x63;&#x61;&#x6c;&#x74;&#x65;&#x63;&#x68;&#x2e;&#x65;&#x64;&#x75;">&#x6b;&#x65;&#x6e;&#x6e;&#x65;&#x64;&#x79;&#x61;&#x40;&#x63;&#x61;&#x6c;&#x74;&#x65;&#x63;&#x68;&#x2e;&#x65;&#x64;&#x75;</a> if interested.