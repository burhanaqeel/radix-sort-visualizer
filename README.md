# Radix Sort Visualizer

A Tkinter app that walks through least-significant-digit radix sort one pass at a time. Enter a list of non-negative integers and it shows the array after each digit position is sorted, until the final sorted result.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Tkinter](https://img.shields.io/badge/Tkinter-FFD43B?style=flat) [![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat)](LICENSE)

![The visualizer showing each digit pass for 170, 45, 75, 90 and 802](docs/images/visualizer.png)

## Quick start

You need Python 3.6 or later with Tkinter. There are no other dependencies.

```sh
git clone https://github.com/burhanaqeel/radix-sort-visualizer.git
cd radix-sort-visualizer
python run.py
```

To install it as a command instead, run `pip install -e .` and then `radix-sort-visualizer`.

## Using it

1. Enter the size of the array.
2. Enter the numbers, separated by spaces. **Load Sample** fills in an example.
3. Click **Start Sorting** to see every pass in the output panel.
4. Click **Reset** to start over.

## Example

For `[170, 45, 75, 90, 802]` the largest number has three digits, so the visualizer runs three stable counting-sort passes:

| Pass | Sorted by | Result |
| --- | --- | --- |
| 1 | Ones | `[170, 90, 802, 45, 75]` |
| 2 | Tens | `[802, 45, 170, 75, 90]` |
| 3 | Hundreds | `[45, 75, 90, 170, 802]` |

Radix sort runs in O(d(n + k)) time, where d is the number of digits, n is the number of elements and k is the base (10).

## Project structure

```text
radixsortvisualizer/visualizer.py   Sorting logic and Tkinter interface
run.py                              Entry point
setup.py                            Package and console script definition
```

## Built with

Python and Tkinter, using only the standard library.

## License

MIT. See [LICENSE](LICENSE).
