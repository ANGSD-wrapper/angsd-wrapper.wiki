Welcome! Installation of ANGSD-wrapper is simple. The ANGSD-wrapper package has a built-in setup routine that downloads most dependencies, as well as a test dataset.

## System Requirements
ANGSD-wrapper needs to be run on a UNIX-type operating system. This includes versions of Linux, BSD, and Mac OS X. It is **strongly** recommended that systems have at least a quad-core processor and 32 gigabytes of RAM.

### Dependencies

The basic dependencies for ANGSD-wrapper are `SAMTools`, `Wget`, and `Git`. Most Linux distributions have `Wget` and `Git` installed by default, however some will not; users will need to download `SAMTools`, and it's dependency [`HTSlib`](https://github.com/samtools/htslib) from its [GitHub page](https://github.com/samtools/samtools) or your package manager.

---
>### Note: Mac Users Have Special Installation Requirements

>You will need to install all three of the basic dependencies to run, as well as the GNU Scientific Library. We recommend using [Homebrew](http://brew.sh/) to manage the installation process. If you use Homebrew, you can install all of the required dependencies from anywhere in your terminal with the following commands:

```bash
brew install git
brew install samtools
brew install wget
brew install gsl
```

---

### Downloading and Installing ANGSD-wrapper

First, we need to clone the ANGSD-wrapper repository. You need to have `git` installed to do this. Alternatively, you can download a zip file from the [releases page](https://github.com/ANGSD-wrapper/angsd-wrapper/releases) or use the download zip button on the home page of the repository.

We'll use `Git` to download ANGSD-wrapper. To do this, type the following commands:

```shell
git clone https://github.com/ANGSD-wrapper/angsd-wrapper.git
cd angsd-wrapper
```

ANGSD-wrapper comes with its own version of [ANGSD](https://github.com/ANGSD/ANGSD), to prevent compatibility-breaking changes in ANGSD from affecting ANGSD-wrapper, as well as a few other programs. In order to compile these programs, you must run the following setup routine:

```shell
./angsd-wrapper setup dependencies
source ~/.bash_profile
```

This will download and install ANGSD, ngsAdmix, ngsTools, and ngsF. All of these programs are downloaded to the `dependencies` directory.

If you would like to run through a tutorial with an example dataset, please go to the [Tutorial](https://github.com/ANGSD-wrapper/angsd-wrapper/wiki/Tutorial) page.


### Recent Compilation Issues
Recently, some newer Unix-based systems (such as Ubuntu 20.04) have obsoleted libraries necessary for compiling ANGSD 0.935 and the contemporary versions of htslib and samtools. This shouldn't be an issue on HPC systems but may cause problems for personal workstations. Based upon a forum post [here](https://askubuntu.com/questions/1261614/ubuntu-20-04-libssl-so-1-0-0-cannot-open-shared-object-file-no-such-file-or-d), a potential solution lies in adding an older OS version's packages to the list of sources for `apt` (a popular package manager in Ubuntu). 

Summarily, the following steps should fix `lib[...].so not found` errors:
* Edit the package sources using `sudo nano /etc/apt/sources.list` 
* Add `deb http://security.ubuntu.com/ubuntu xenial-security main` to end of the file
* `sudo apt update` to update the package manager's known package listings
* `sudo apt install lib[...]`, such as `sudo apt install libssl1.0.0`