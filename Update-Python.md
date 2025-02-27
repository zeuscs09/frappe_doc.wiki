Your system is currently running Python 3.10.12. If you want to upgrade to a newer version, follow one of these methods:

Option 1: Install Python from Ubuntu Repositories (Stable, Recommended)

This method installs the latest Python version available in Ubuntu’s official repositories.

Steps:
	1.	Update package lists:

sudo apt update && sudo apt upgrade -y


	2.	Install the latest available Python version:

sudo apt install python3 -y


	3.	Verify the installed version:

python3 --version



If your system already has the latest version available in the repository, you may not see any changes. If you need a newer version, proceed to the next option.

Option 2: Install Python from Deadsnakes PPA (Newer Versions)

If the latest version in the default Ubuntu repository isn’t what you need, you can use Deadsnakes PPA to install a more recent version.

Steps:
	1.	Add the Deadsnakes PPA repository:

sudo add-apt-repository ppa:deadsnakes/ppa -y
sudo apt update


	2.	Install a specific Python version (e.g., 3.12):

sudo apt install python3.12 -y


	3.	Check the installed version:

python3.12 --version


	4.	Set Python 3.12 as the default (Optional):

sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.12 1
sudo update-alternatives --config python3


	5.	Verify again:

python3 --version

Option 3: Build and Install Python from Source (Latest Version)

This method is useful if you need the absolute latest version.

Steps:
	1.	Install dependencies:

sudo apt update
sudo apt install -y build-essential libffi-dev libssl-dev zlib1g-dev \
    libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
    libncursesw5-dev xz-utils tk-dev libxml2-dev libxmlsec1-dev \
    liblzma-dev libgdbm-dev libnss3-dev


	2.	Download and extract the latest Python source (replace the version as needed):

cd /usr/src
sudo wget https://www.python.org/ftp/python/3.12.1/Python-3.12.1.tgz
sudo tar xzf Python-3.12.1.tgz
cd Python-3.12.1


	3.	Compile and install:

sudo ./configure --enable-optimizations
sudo make -j$(nproc)
sudo make altinstall


	4.	Verify the installed version:

python3.12 --version


	5.	Set Python 3.12 as default (Optional):

sudo update-alternatives --install /usr/bin/python3 python3 /usr/local/bin/python3.12 1
sudo update-alternatives --config python3


	6.	Check again:

python3 --version

Bonus: Update pip

After upgrading Python, update pip as well:

python3 -m ensurepip --upgrade
python3 -m pip install --upgrade pip

Which method should you use?
	•	If you just want a stable update, use Option 1 (Ubuntu Repo).
	•	If you need a newer version but don’t want to build from source, use Option 2 (Deadsnakes PPA).
	•	If you need the latest Python version, use Option 3 (Build from Source).

sudo apt update
sudo apt install python3.12-venv -y