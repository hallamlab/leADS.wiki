
# Installing leADS

Run the following commands to clone the repository to an appropriate location:

``git clone https://github.com/hallamlab/leADS.git``

For all experiments, navigate to ``src`` folder then run the commands of your choice. For example, to display *leADS*"s running options use: `python main.py --help`. It should be self-contained.


# System requirements and dependencies

The codebase is tested to work under Python 3.7. Python 2.x isn't supported and never will be, sorry for any inconvenience. Installing leADS by cloning the development version from GitHub will require you to install dependencies that you do not already have installed.

Required packages include:
- [Anaconda](https://www.anaconda.com/)
- [NumPy](https://numpy.org/) (>= 1.15)
- [scikit-learn](https://scikit-learn.org/stable/) (>= 0.20)
- [pandas](https://pandas.pydata.org/) (>= 0.23)
- [NetworkX](https://networkx.org/) (>= 2.2)
- [scipy](https://www.scipy.org/index.html) (==1.2)

To install the dependencies run the following command:


``pip install -r requirements.txt``