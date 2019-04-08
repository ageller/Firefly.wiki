## Base installation
To install Firefly (on any operating system), please clone this GitHub repository :
```
$ git clone --recursive https://github.com/ageller/Firefly.git
```
The `--recursive` flag is necessary to obtain the [`firefly_api`](https://github.com/agurvich/firefly_api) python frontend. If you forget the `--recursive` flag you can follow the instructions on [this stackexchange thread](https://stackoverflow.com/questions/11358082/empty-git-submodule-folder-when-repo-cloned) to update the `firefly_api` submodule. 

Or, if you prefer, you can download the zip file and unpack it. However, you will not be able to pull updated versions of the code (or submit a pull request when you add a cool new feature!).

You will also require an internet browser; we recommend Firefox or Google Chrome. To import your own data into Firefly, you will also require python; we recommend installing [Anaconda](https://www.anaconda.com/download/) Python version 3.x .

## Installing Firefly for use with yt
If you are using [yt](https://yt-project.org) you will also need to either add the [frozen copy of `firefly_api`](https://github.com/agurvich/firefly_api/tree/aea17c6efe627de2a8f72357442f084e793a21b8) that comes packaged with this repository to your `PYTHONPATH` environment variable or pip install the latest version of [`firefly_api`](https://pypi.org/project/firefly-api/) so that yt will be able to find `firefly_api`.
