The WM_Hackathon project contains a basic agent that can solve the match the sample task. It is provided as a basis for improved agents.
This page explains how you can easily set up a development environment for this project.
There are two approaches, you can use a Docker container, or set up a Conda environment.
If you are using a Mac, the Docker container does not work fully i.e. it is not possible to view the graphical user interface. Therefore, if you want to play the challenge manually and you are using a Mac, you should choose the Conda option.
 <br>WM_Hackathonプロジェクトには、サンプルタスクの一致を解決できる基本的なエージェントが含まれています。これは、改善されたエージェントの基礎として提供されます。このページでは、このプロジェクトの開発環境を簡単にセットアップする方法について説明します。 2つのアプローチがあります。Dockerコンテナーを使用するか、Conda環境をセットアップすることができます。 Macを使用している場合、Dockerコンテナは完全には機能しません。つまり、グラフィカルユーザーインターフェイスを表示することはできません。したがって、手動でチャレンジをプレイしたい場合で、Macを使用している場合は、Condaオプションを選択する必要があります。

# Table of Contents <br>目次
1. [Using Docker for your Development Environment](https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#using-docker-for-your-development-environment) <br>[開発環境でのDockerの使用]（https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#using-docker-for-your-development-environment）
2. [Set up your own Development Environment](https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#set-up-your-own-development-environment) <br>[独自の開発環境をセットアップする]（https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#set-up-your-own-development-environment）
3. [GPU Usage](https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#gpu-usage) <br>[GPUの使用法]（https://github.com/wbap/WM_Hackathon/wiki/Development-Environment#gpu-usage）


# Using Docker for your Development Environment <br>開発環境でのDockerの使用

## Requirements <br>要件
- Docker
    - Follow instructions on [website](https://www.docker.com) to set it up locally (depends on your environment) <br>[ウェブサイト]（https://www.docker.com）の指示に従って、ローカルにセットアップします（環境によって異なります）
    - Windows <br>ウィンドウズ
        - Docker Desktop for Windows <br>Windows用のDockerデスクトップ
            - WSL2 “Windows Subsystem for Linux” (Follow [instructions](https://docs.microsoft.com/en-us/windows/wsl/install-win10#manual-installation-steps):  Manual Installation Step 1 - 5) <br>WSL2「WindowsSubsystemfor Linux」（[手順]（https://docs.microsoft.com/en-us/windows/wsl/install-win10#manual-installation-steps）：手動インストールステップ1〜5）に従ってください
- X11 if you want to display a GUI <br>GUIを表示したい場合はX11
    - Windows <br>ウィンドウズ
        - For example, [VcXsrv Windows X Server](https://sourceforge.net/projects/vcxsrv/) (Enter ‘-ac’ as a Additional parameters when starting XLaunch) <br>例：[VcXsrv Windows X Server]（https://sourceforge.net/projects/vcxsrv/）（XLaunchを起動するときに追加パラメーターとして「-ac」を入力します）

- NVIDIA Docker Package (if you have an NVIDIA GPU) <br>NVIDIA Dockerパッケージ（NVIDIA GPUをお持ちの場合）
    - NOTE: This will not apply if you are using a Mac / Windows. <br>注：これは、Mac / Windowsを使用している場合には適用されません。
    - Follow instructions on [website](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installing-on-ubuntu-and-debian) <br>[ウェブサイト]（https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#installing-on-ubuntu-and-debian）の指示に従ってください

- Source code <br>ソースコード
	- WM_Hackathon [repository](https://github.com/wbap/WM_Hackathon) <br>WM_Hackathon [リポジトリ]（https://github.com/wbap/WM_Hackathon）
	- cerenaut-pt-core [repository](https://github.com/Cerenaut/cerenaut-pt-core) <br>cerenaut-pt-core [リポジトリ]（https://github.com/Cerenaut/cerenaut-pt-core）
	- NOTE: With [Git for Windows](https://gitforwindows.org/), do not set the line-ending to “Checkout Windows-style”(core.autocrlf=true). <br>注：[Git for Windows]（https://gitforwindows.org/）では、行末を「Checkout Windows-style」（core.autocrlf = true）に設定しないでください。

## Background <br>バックグラウンド
This deployment solution allows you to run the software on any machine running docker. The environment is set up for you already. 
You will have a local copy of the code for development with your preferred tools. It will be mounted inside the container for running.
 <br>このデプロイメントソリューションを使用すると、Dockerを実行している任意のマシンでソフトウェアを実行できます。環境はすでに設定されています。お好みのツールで開発するためのコードのローカルコピーがあります。コンテナ内に取り付けて実行します。

There is a Docker Image called `wb_wm_hackathon` available on Docker Hub. It contains the environment setup to run the software. 
When you run a command using the scripts in this folder, the Image will be automatically downloaded, cached on your local machine, and used to create a container. Your commands will then be run inside the container.
 <br>DockerHubで利用可能な `wb_wm_hackathon`と呼ばれるDockerイメージがあります。これには、ソフトウェアを実行するための環境設定が含まれています。このフォルダー内のスクリプトを使用してコマンドを実行すると、イメージが自動的にダウンロードされ、ローカルマシンにキャッシュされ、コンテナーの作成に使用されます。その後、コマンドはコンテナ内で実行されます。

The container allows you to utilise the GPU if your machine has one (Linux Only).
It will also by default, utilise X11 on your machine to display the GUI, which is relevant when you want to play the game as a human and see the screen (as opposed to letting the agent play the game without displaying anything to the user). Note that this is not supported for Macs. 
If you are using a Mac, you can easily create a conda environment to run the software (more below)
 <br>コンテナを使用すると、マシンにGPUがある場合にGPUを利用できます（Linuxのみ）。また、デフォルトでは、マシンのX11を使用してGUIを表示します。これは、人間としてゲームをプレイして画面を見たい場合に関連します（エージェントにユーザーに何も表示せずにゲームをプレイさせるのではなく） 。これはMacではサポートされていないことに注意してください。 Macを使用している場合は、ソフトウェアを実行するためのconda環境を簡単に作成できます（以下を参照）。


## Getting Started <br>入門
1. Clone the code <br>コードのクローンを作成する
	- WM_Hackathon repository <br>WM_Hackathonリポジトリ
	- cerenaut-pt-core repository <br>cerenaut-pt-coreリポジトリ
3. Running the code <br>コードの実行
    - Navigate to the repository root folder <br>リポジトリのルートフォルダに移動します
    - All you need to do is pass a given command to the script `deployment/run-docker.sh` to run it in the container. <br>必要なのは、指定されたコマンドをスクリプト `deployment / run-docker.sh`に渡して、コンテナーで実行することだけです。
    - The full usage instructions are: <br>完全な使用方法は次のとおりです。
    `run-docker.sh [absolute path to wm code] [absolute path to cerenaut-pt-core code] [boolean for GPU or not] [command and params to run in container]`
    - Windows <br>ウィンドウズ
        - Use the script `deployment/run-docker.ps1` on Windows PowerShell. <br>WindowsPowerShellでスクリプト `deployment / run-docker.ps1`を使用します。
 <br>    `run-docker.sh [wmコードへの絶対パス] [cerenaut-pt-coreコードへの絶対パス] [GPUのブール値かどうか] [コンテナで実行するコマンドとパラメータ]`


    Examples:
 <br>    例：

    `deployment/run-docker.sh ~/Dev/WM_Hackathon ~/Dev/cerenaut-pt-core false python keyboard_agent.py m2s-v0 configs/m2s_env.json`
 <br>    `deployment / run-docker.sh〜 / Dev / WM_Hackathon〜 / Dev / cerenaut-pt-core false python Keyboard_agent.py m2s-v0 configs / m2s_env.json`

    See [Getting Started](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started) for examples of other commands that can be run e.g. to pretrain the visual cortex or to train the agent to complete the M2S task.
 <br>    実行できる他のコマンドの例については、[Getting Started]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started）を参照してください。視覚野を事前トレーニングするか、M2Sタスクを完了するようにエージェントをトレーニングします。

    NOTE: If you are on Ubuntu, you'll need to use `sudo`
 <br>    注：Ubuntuを使用している場合は、 `sudo`を使用する必要があります

    NOTE: With `deployment/run-docker.ps1` on Windows PowerShell, `~` cannot be used. Please use the full path.
 <br>    注：WindowsPowerShellの `deployment / run-docker.ps1`では、` 〜`は使用できません。フルパスを使用してください。

4. Development <br>発達
    - While running the code, you can monitor and debug using Tensorboard. <br>コードの実行中に、Tensorboardを使用して監視およびデバッグできます。
    - The host port `localhost:6006` is mapped to `6006` in the container, which is the default port for Tensorboard. <br>ホストポート `localhost：6006`は、Tensorboardのデフォルトポートであるコンテナ内の` 6006`にマップされます。
    - You will need to run Tensorboard first, which can be accomplished by getting a shell in the container. <br>最初にTensorboardを実行する必要があります。これは、コンテナーにシェルを取得することで実行できます。
    - See Docker documentation. In brief: <br>Dockerのドキュメントを参照してください。簡単に言うと：
        - see which containers are running with `docker ps` <br>`dockerps`で実行されているコンテナを確認する
        - copy the container ID, then <br>コンテナIDをコピーしてから
        - `docker exec -it [container ID] bash` <br>`docker exec -it [コンテナID] bash`

## Custom Container <br>カスタムコンテナ
You can modify and build your own dev environment.
First modify the Dockerfile to your spec. 
Then use the script `build-docker.sh [image name]` to build a local copy of the image.
 <br>独自の開発環境を変更および構築できます。まず、Dockerfileを仕様に合わせて変更します。次に、スクリプト `build-docker.sh [image name]`を使用して、イメージのローカルコピーをビルドします。

You can then modify the `run-docker.sh` script to refer to your custom image name, and run as above.
 <br>次に、 `run-docker.sh`スクリプトを変更して、カスタムイメージ名を参照し、上記のように実行できます。

## Using Tensorboard <br>Tensorboardの使用
The suggested way to use Tensorboard, is to run it locally on the host, not in the Docker container. That way, you have more control over how it is run, and it won't be shut down when you stop the container.
 <br>Tensorboardを使用するための推奨される方法は、Dockerコンテナーではなく、ホスト上でローカルに実行することです。そうすることで、実行方法をより細かく制御でき、コンテナーを停止してもシャットダウンされません。

The local source code folder is mounted into the Docker container and the outputs will be in the `/run` subfolder. Pass this in as the location of summary files for Tensorboard.
 <br>ローカルソースコードフォルダーはDockerコンテナーにマウントされ、出力は `/ run`サブフォルダーにあります。これをTensorboardのサマリーファイルの場所として渡します。

i.e. `tensorboard --logdir=WM_Hackathon/run`
 <br>つまり、 `tensorboard --logdir = WM_Hackathon / run`

Note that it is also possible to run Tensorboard in the Docker container. The `run-in-docker.sh` script already maps the default Tensorboard port to the localhost. To run it, you will need to manually get a shell into your Docker container or modify the `run-in-docker.sh` scripts.
 <br>DockerコンテナでTensorboardを実行することも可能であることに注意してください。 `run-in-docker.sh`スクリプトは、すでにデフォルトのTensorboardポートをローカルホストにマップしています。これを実行するには、シェルをDockerコンテナに手動で取り込むか、 `run-in-docker.sh`スクリプトを変更する必要があります。

# Set up your own Development Environment <br>独自の開発環境をセットアップする
This is useful if you use a Mac and you want to see the PyGame GUI (which is a special case that does not work).
The instructions show how you can create your own Conda environment for development and running.
 <br>これは、Macを使用していて、PyGame GUI（これは機能しない特殊なケースです）を見たい場合に便利です。手順は、開発および実行用に独自のConda環境を作成する方法を示しています。

## Requirements <br>要件
- Source code <br>ソースコード
    - WM_Hackathon [repository](https://github.com/wbap/WM_Hackathon) <br>WM_Hackathon [リポジトリ]（https://github.com/wbap/WM_Hackathon）
    - cerenaut-pt-core [repository](https://github.com/Cerenaut/cerenaut-pt-core) <br>cerenaut-pt-core [リポジトリ]（https://github.com/Cerenaut/cerenaut-pt-core）
- Conda <br>コンダ
    - Follow instructions on [website](https://www.anaconda.com) to set it up locally ([miniconda](https://docs.conda.io/en/latest/miniconda.html) is enough for the following). <br>[ウェブサイト]（https://www.anaconda.com）の指示に従ってローカルに設定します（[miniconda]（https://docs.conda.io/en/latest/miniconda.html）で十分です。 ）。
   
## Getting Started <br>入門
1. Clone the code <br>コードのクローンを作成する
	- WM_Hackathon repository <br>WM_Hackathonリポジトリ
	- cerenaut-pt-core repository <br>cerenaut-pt-coreリポジトリ

2. The file `WM_Hackathon/deployment/environment.yaml` defines all of the dependencies that are required. <br>ファイル `WM_Hackathon / deployment / environment.yaml`は、必要なすべての依存関係を定義します。
You can use it to create a conda environment with the command below, see instructions [here](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file).:
 <br>以下のコマンドでconda環境を作成できます。手順[こちら]（https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#）を参照してください。 create-an-environment-from-an-environment-yml-file）.:

```
conda env create -f environment.yml
```

3. Then, when you want to dev and run, change into the environment. This is a platform specific command. It is usually: <br>次に、開発して実行する場合は、環境に変更します。これはプラットフォーム固有のコマンドです。通常は次のとおりです。

```
conda activate wm_env
```

On same systems you may need to use:
 <br>同じシステムで、以下を使用する必要がある場合があります。

```
source activate wm_env
```

4. Install custom Gym environment: <br>カスタムジム環境をインストールします。
You need to pre-install the custom Gym environments contained in this repository.
 <br>このリポジトリに含まれているカスタムGym環境をプレインストールする必要があります。

```
cd WM_Hackathon
pip install --ignore-installed --no-deps -e .
```

5. Finally, you need to setup a dependency, the project `cerenaut-pt-core` by following the `README.md`. In brief, navigate to the folder and then use the following command: <br>最後に、 `README.md`に従って、依存関係、プロジェクト` cerenaut-pt-core`を設定する必要があります。簡単に言うと、フォルダーに移動してから、次のコマンドを使用します。

```
python setup.py develop
```

# GPU Usage <br>GPUの使用法

## Pre-training with PyTorch <br>PyTorchを使用した事前トレーニング

For any non-agent model pre-training (e.g. vision components), the framework will automatically detect and use the GPU when available. You can verify that PyTorch can detect and use the GPU in your environment (Docker or otherwise), by running `python -c 'import torch; print(torch.cuda.is_available())'` which should return `True` if PyTorch can utilise the GPU.
 <br>非エージェントモデルの事前トレーニング（ビジョンコンポーネントなど）の場合、フレームワークは利用可能な場合にGPUを自動的に検出して使用します。 `python -c'import torchを実行することで、PyTorchが環境（Dockerまたはその他）でGPUを検出して使用できることを確認できます。 print（torch.cuda.is_available（）） '`これは、PyTorchがGPUを利用できる場合は` True`を返す必要があります。

If this returns `False` and you have a functioning GPU, this could mean that the CUDA versions are not aligned with the relevant PyTorch version or your system's NVIDIA driver. Please report any issues you encounter on the Slack.
 <br>これが `False`を返し、GPUが機能している場合、これはCUDAバージョンが関連するPyTorchバージョンまたはシステムのNVIDIAドライバーと整合していないことを意味している可能性があります。 Slackで発生した問題を報告してください。

## Training Agents with Ray <br>レイによるトレーニングエージェント

Ray does not automatically detect and utilise the GPU, and it has to be explicitly specified in your agent configuration file. To modify these settings, you can update the `agent_av.json` file (or equivalent) and modify the `agent` section in JSON file.
 <br>RayはGPUを自動的に検出して利用しないため、エージェント構成ファイルで明示的に指定する必要があります。これらの設定を変更するには、 `agent_av.json`ファイル（または同等のもの）を更新し、JSONファイルの` agent`セクションを変更します。

Set `num_gpus` to the number of GPUs available in your environment, and set `num_gpus_per_worker` to number of workers you would like to deploy per GPU. The setting of these parameters will entirely depend on your environment and system. Typically, algorithms such as A3C, will be more limited by the CPU rather than the GPU.
 <br>`num_gpus`を環境で使用可能なGPUの数に設定し、` num_gpus_per_worker`をGPUごとにデプロイするワーカーの数に設定します。これらのパラメータの設定は、環境とシステムに完全に依存します。通常、A3Cなどのアルゴリズムは、GPUではなくCPUによって制限されます。

During evaluation, the competition will be using CPU only for inference, so please ensure that the `agent_av_pretrained.json` file in your final submission to the competition is only configured for the CPU. <br>評価中、コンテストでは推論にのみCPUが使用されるため、コンテストへの最終提出の `agent_av_pretrained.json`ファイルがCPU専用に構成されていることを確認してください。
