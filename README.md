## Installation

Rough list of commands executed to make this work, needs to be extended with the correct order, paths etc.

install and build isaac sim 5.0
git clone -b feature/isaacsim_5_0 https://github.com/isaac-sim/IsaacLab.git
conda create -n qmini python=3.11
conda activate qmini
ln -s ../isaacsim/_build/linux-x86_64/release _isaac_sim
source ../IsaacSim/_build/linux-x86_64/release/setup_conda_env.sh
./isaaclab.sh -i
python -m pip install -e source/qmini

