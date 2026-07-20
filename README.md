# Biologically realistic neuron: morphology and biophysical properties

1. Create `neuron` conda environment:

```{shell}
conda env create -f neuron.yml
```

2. Activate the environment:

```{shell}
conda activate neuron
```

3. Compile NEURON .mod files:

```{shell}
nrnivmodl
```

4. Run the example:

```{shell}
nrniv main.hoc -
```
