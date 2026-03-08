# dsci310ia5py

Package for DSCI 310 IA5

## Installation

```bash
$ pip install dsci310ia5py
```

## Usage

`dsci310ia5` can be used to count words in a text file and plot results
as follows:

```python
from dsci310ia5.counting import count_words
from dsci310ia5.plotting import plot_words
import matplotlib.pyplot as plt

file_path = "test.txt"  # path to your file
counts = count_words(file_path)
fig = plot_words(counts, n=10)
plt.show()

## Contributing

Interested in contributing? Check out the contributing guidelines. Please note that this project is released with a Code of Conduct. By contributing to this project, you agree to abide by its terms.

## License

`dsci310ia5py` was created by Aden Chan. It is licensed under the terms of the MIT license.

## Credits

`dsci310ia5py` was created with [`cookiecutter`](https://cookiecutter.readthedocs.io/en/latest/) and the `py-pkgs-cookiecutter` [template](https://github.com/py-pkgs/py-pkgs-cookiecutter).
