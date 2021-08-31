# Table of Contents <br>目次
1. [Requirements](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#requirements) <br>[要件]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#requirements）
2. [Tasks](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#tasks) <br>[タスク]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#tasks）
3. [Agent architecture](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#agent-architecture) <br>[エージェントアーキテクチャ]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#agent-architecture）
4. [Human gameplay](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#human-gameplay) <br>[人間のゲームプレイ]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#human-gameplay）
5. [Stub Agent gameplay](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started#stub-agent-gameplay) <br>[スタブエージェントのゲームプレイ]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started#stub-agent-gameplay）
6. [Validation](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation) <br>[検証]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation）
7. [Visualisations](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#visualisations) <br>[視覚化]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#visualisations）
8. [Unit tests](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#unit-tests) <br>[ユニットテスト]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#unit-tests）

# Requirements <br>要件
You must have a Development Environment to develop and run the code. You can use a Docker container that has already been prepared, or set it up yourself. See [Development Environment](https://github.com/wbap/WM_Hackathon/wiki/Development-Environment) for more information.
 <br>コードを開発して実行するには、開発環境が必要です。すでに準備されているDockerコンテナーを使用することも、自分でセットアップすることもできます。詳細については、[開発環境]（https://github.com/wbap/WM_Hackathon/wiki/Development-Environment）を参照してください。

# Overview <br>概要
This repository contains a base agent (with stubs for some brain regions) and a set of tasks, including the competition task, DM2S. The base agent is provided as a working baseline for you to build on. You can change any part you wish, but the intention is for you to focus on adding working memory to enable the agent to solve the DM2S task.
 <br>このリポジトリには、ベースエージェント（一部の脳領域のスタブを含む）と、競合タスクであるDM2Sを含む一連のタスクが含まれています。基本エージェントは、構築するための作業ベースラインとして提供されます。任意の部分を変更できますが、エージェントがDM2Sタスクを解決できるように、作業メモリーの追加に集中することを目的としています。

The Agent comprises an active vision system, a pre-trained visual cortex, and other brain regions trained by Reinforcement Learning.
The system architecture is described at [Architecture](https://github.com/wbap/WM_Hackathon/wiki/Architecture)
 <br>エージェントは、アクティブな視覚システム、事前に訓練された視覚野、および強化学習によって訓練された他の脳領域で構成されています。システムアーキテクチャについては、[アーキテクチャ]（https://github.com/wbap/WM_Hackathon/wiki/Architecture）で説明されています。

## Tasks <br>タスク
There are 4 tasks included in this repository, described below. The first 3 of them are validation tasks. They do not solve the full DM2S task, but are designed to validate various aspects of the system.
The final task is DM2S, which the agent cannot solve in its current form.
 <br>このリポジトリには、以下に説明する4つのタスクが含まれています。それらの最初の3つは検証タスクです。これらは完全なDM2Sタスクを解決するわけではありませんが、システムのさまざまな側面を検証するように設計されています。最後のタスクはDM2Sであり、エージェントは現在の形式では解決できません。

The tasks are:
1. **Simple task** - A grid world, in which the agent must move to a goal position. Then the goal moves to a new position. <br>**簡単なタスク**-エージェントがゴール位置に移動する必要があるグリッドワールド。その後、ゴールは新しい位置に移動します。
2. **Match-to-Sample (M2S) task**. An agent is shown a sample, and then given a choice of two other samples to match it. The correct match will be the same in one attribute, such as colour or shape. False matches vary in the necessary attribute. The relevant attribute varies from game to game, and the correct logic is learned by watching a tutor play the game first. <br>**サンプルに一致（M2S）タスク**。エージェントにはサンプルが表示され、それに一致する他の2つのサンプルの選択肢が与えられます。正しい一致は、色や形などの1つの属性で同じになります。誤った一致は、必要な属性によって異なります。関連する属性はゲームごとに異なり、チューターが最初にゲームをプレイするのを見ると、正しいロジックが学習されます。
3. **Move-to-Light (M2L) task** - A simple test case for the active vision system. See [[Active Vision System]] for more information. <br>** Move-to-Light（M2L）タスク**-アクティブビジョンシステムの簡単なテストケース。詳細については、[[アクティブビジョンシステム]]を参照してください。
4. **Delayed Match-to-Sample (DM2S) task** As M2S, but the sample to match is displayed briefly before the possible choices are displayed. The sample to match must be memorized. The rules of the game <br>**サンプル一致（DM2S）タスクの遅延** M2Sと同じですが、一致するサンプルが短時間表示されてから、可能な選択肢が表示されます。一致するサンプルを記憶する必要があります。ゲームのルール
 <br>タスクは次のとおりです。

Note that M2S is a simplified version of DM2S, without a delay. The stubbed architecture solves this _without_ active vision enabled. It is the main validation test. Running it is explained in [Validation](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation) below. 
 <br>M2SはDM2Sの簡略版であり、遅延がないことに注意してください。スタブアーキテクチャは、アクティブビジョンが有効になっていないこの問題を解決します。これが主な検証テストです。実行については、以下の[検証]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation）で説明されています。

## Vision Systems <br>ビジョンシステム
The base agent can be configured for passive or active vision in the agent config file.
In passive vision mode, only one image of the environment is captured for the vision system, referred to by default as `full`. 
In [active vision](https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System) mode, there is an image for the `fovea` and for the `periphery`. See the [Active Vision](https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System) page for more information. Details on running the Active Vision validation are also below in the [Validation](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation) section.
 <br>基本エージェントは、エージェント構成ファイルでパッシブビジョンまたはアクティブビジョン用に構成できます。パッシブビジョンモードでは、環境の1つの画像のみがビジョンシステム用にキャプチャされ、デフォルトでは「フル」と呼ばれます。 [アクティブビジョン]（https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System）モードでは、「中心窩」と「周辺」の画像があります。詳細については、[Active Vision]（https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System）ページを参照してください。 Active Vision検証の実行の詳細については、以下の[検証]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#validation）セクションにもあります。

# Human gameplay <br>人間のゲームプレイ
These tests allow you to evaluate custom env gameplay manually. This helps you get a feel for the games and rules.
 <br>これらのテストにより、カスタム環境のゲームプレイを手動で評価できます。これは、ゲームとルールの感触をつかむのに役立ちます。

## Simple RL task <br>単純なRLタスク
`python keyboard_agent.py simple-v0 configs/simple_env_human.json`

 Keys: `1`-Up, `2`-Right, `3`-Down, `2`-Left
 <br> キー： `1`-上、` 2`-右、 `3`-下、` 2`-左

## Match to Sample task <br>サンプルタスクに一致
`python keyboard_agent.py m2s-v0 configs/m2s_env.json `

 Keys: `1`-Left, `2`-Right
 <br> キー： `1`-左、` 2`-右

## Delayed Match to Sample task <br>サンプルタスクへの遅延一致
`python keyboard_agent.py dm2s-v0 configs/dm2s_env.json `

 Keys: `1`-Left, `2`-Right
 <br> キー： `1`-左、` 2`-右

# Stub Agent gameplay <br>スタブエージェントのゲームプレイ

Before training the agent, parts of the model must be pre-trained on a custom environment without rewards.
The pre-trained models (as checkpoint files) are available in the repository - for both passive and active vision modes.
 <br>エージェントをトレーニングする前に、モデルの一部を報酬なしのカスタム環境で事前トレーニングする必要があります。事前にトレーニングされたモデル（チェックポイントファイルとして）は、パッシブビジョンモードとアクティブビジョンモードの両方でリポジトリで利用できます。

However, you are welcome to perform pre-training yourself, especially if you'd like to deviate from the existing models by modifying the hyperparameters.
 <br>ただし、特にハイパーパラメータを変更して既存のモデルから逸脱したい場合は、事前トレーニングを自分で実行することを歓迎します。

There are two parts: 
1. Pre-generate some data from the environment. <br>環境からいくつかのデータを事前に生成します。
2. Pre-train model modules on this data. <br>このデータでモデルモジュールを事前トレーニングします。
 <br>2つの部分があります：

## Pre-generating data <br>事前生成データ
Data is pre-generated by running an environment with a (by default) random action policy. The observations are recorded for later iid sampling. 
 <br>データは、（デフォルトで）ランダムアクションポリシーを使用して環境を実行することによって事前に生成されます。観測値は、後のiidサンプリングのために記録されます。

Examples:
 <br>例：

### Match to Sample <br>サンプルに一致
`python generate.py m2s-v0 configs/m2s_env.json 2000 ./data/gen_m2s`

### Delayed Match to Sample <br>サンプルへの遅延一致
`python generate.py dm2s-v0 configs/dm2s_env.json 2000 ./data/gen_dm2s`

## Pre-training modules <br>事前トレーニングモジュール
Each module that requires pre-training should be pre-trained separately. Examples:
 <br>事前トレーニングが必要な各モジュールは、個別に事前トレーニングする必要があります。例：

### Passive Vision (used for Match to Sample validatio) <br>パッシブビジョン（サンプル検証への一致に使用）

`python pretrain_visual_cortex.py --config ./configs/pretrain_full.json --env m2s-v0 --env-config ./configs/m2s_env.json --env-data-dir=./data/gen_m2s --env-obs-key=full --model-file=./data/pretrain/full.pt --epochs 7`

### Active Vision (required for Delayed Match to Sample) <br>アクティブビジョン（サンプルとの遅延一致に必要）

**Fovea**
 <br>**中心窩**

`python pretrain_visual_cortex.py --config ./configs/pretrain_fovea.json --env dm2s-v0 --env-config ./configs/dm2s_env.json --env-data-dir=./data/gen_dm2s --env-obs-key=fovea --model-file=./data/pretrain/fovea.pt --epochs 10`

**Peripheral**
 <br>**周辺**

`python pretrain_visual_cortex.py --config ./configs/pretrain_peripheral.json --env dm2s-v0 --env-config ./configs/dm2s_env.json --env-data-dir=./data/gen_dm2s --env-obs-key=peripheral --model-file=./data/pretrain/peripheral.pt --epochs 10`

To view the output of pretraining, you can examine the Tensorboard output in the `./run` directory (see the [Visualisation](https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#visualisations) section below).
 <br>事前トレーニングの出力を表示するには、 `。/ run`ディレクトリにあるTensorboardの出力を確認できます（[視覚化]（https://github.com/wbap/WM_Hackathon/wiki/Getting-Started/#visualisations）セクションを参照してください）。未満）。

To start Tensorboard in this folder, use a command such as:
 <br>このフォルダでTensorboardを起動するには、次のようなコマンドを使用します。

`tensorboard --logdir . --port=6008 --samples_per_plugin images=200`

## Training the RL agent <br>RLエージェントのトレーニング
This actually trains the Reinforcement-Learning parts of the Agent on the task. It reloads pretrained networks for posterior cortex and other brain modules that are not trained rapidly or via RL.
 <br>これは実際に、タスクに関するエージェントの強化学習部分をトレーニングします。それは、急速にまたはRLを介して訓練されていない後部皮質および他の脳モジュールのために事前に訓練されたネットワークをリロードします。

Command structure: 
 <br>コマンド構造：
`python train_agent.py TASK_ENV TASK_ENV_CONFIG_FILE STUB_ENV_CONFIG_FILE AGENT_CONFIG_FILE`

Note that STUB_ENV_CONFIG_FILE should configure and reload pretrained networks (e.g. Cortex). 
 
AGENT_CONFIG_FILE should configure the RL-trained agent network[s].
 <br>STUB_ENV_CONFIG_FILEは、事前にトレーニングされたネットワーク（Cortexなど）を構成して再ロードする必要があることに注意してください。 AGENT_CONFIG_FILEは、RLでトレーニングされたエージェントネットワークを構成する必要があります。

Example:
 <br>例：

`python train_agent.py m2s-v0 configs/m2s_env.json configs/stub_agent_env_full.json configs/stub_agent_full.json`

This command will train the default stub agent on the full image, using a pretrained visual cortex, and learn via RL to play the M2S task.
 <br>このコマンドは、事前にトレーニングされた視覚野を使用して、画像全体でデフォルトのスタブエージェントをトレーニングし、RLを介してM2Sタスクを実行することを学習します。

To work effectively, you will need to pre-train the visual cortices. If you don't want to load a pre-trained model, you can set the field `"load"` to `null` in STUB_ENV_CONFIG_FILE.
 <br>効果的に機能するには、視覚野を事前にトレーニングする必要があります。事前にトレーニングされたモデルをロードしたくない場合は、STUB_ENV_CONFIG_FILEでフィールド `" load "`を `null`に設定できます。

# Validation <br>検証
## Base Agent validation <br>ベースエージェントの検証

This section describes the steps that can be performed to validate the functionality of the provided base agent, and that the architecture as a whole can solve tasks. First, play the game manually (step 1). 
Then the base agent, with a view of the full image can operate. It is trained via RL on the M2S task (step 2).
 <br>このセクションでは、提供された基本エージェントの機能を検証するために実行できる手順と、アーキテクチャ全体でタスクを解決できる手順について説明します。まず、手動でゲームをプレイします（ステップ1）。次に、イメージ全体を表示するベースエージェントが動作できます。 M2Sタスク（ステップ2）でRLを介してトレーニングされます。

1. `python keyboard_agent.py m2s-v0 configs/m2s_env.json` 
2. `python train_agent.py m2s-v0 configs/m2s_env.json configs/stub_agent_env_full.json configs/stub_agent_full.json`


Example output:
 <br>出力例：
`353: reward  -5.86/  0.19/  5.98 len 100.00`

The format of the message is:
 <br>メッセージの形式は次のとおりです。
`[step]: reward [min]/ [mean]/ [max] [# measurements per epoch]
It should optimize to around 0/4.5/6.
 <br>約0 / 4.5 / 6に最適化する必要があります。

An example screenshot from Tensorboard showing plots of these quantities is shown below.
 <br>これらの量のプロットを示すTensorboardのスクリーンショットの例を以下に示します。

![Stub Agent Validation Tensorboard](https://github.com/wbap/WM_Hackathon/blob/master/resources/stub%20agent%20validation%20tensorboard.png)

## Active Vision validation <br>アクティブビジョンの検証
Follow the steps at [Active Vision System](https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System)
 <br>[アクティブビジョンシステム]（https://github.com/wbap/WM_Hackathon/wiki/Active-Vision-System）の手順に従います

# Visualisations <br>視覚化
[Tensorboard](https://www.tensorflow.org/tensorboard) is the primary method for visualisations for monitoring and debugging. `Summary` files are written to disk during code execution. By default, they are written to the `./runs` folder. From the command line, run Tensorboard, which serves a web page GUI (by default at `localhost:6006`) to inspect the values that have been written (including scalar plots, images and more).
 <br>[Tensorboard]（https://www.tensorflow.org/tensorboard）は、監視とデバッグのための視覚化の主要な方法です。 `Summary`ファイルはコード実行中にディスクに書き込まれます。デフォルトでは、これらは `。/ runs`フォルダーに書き込まれます。コマンドラインから、WebページGUI（デフォルトでは `localhost：6006`）を提供するTensorboardを実行して、書き込まれた値（スカラープロット、画像などを含む）を検査します。

The agent training and pre-training scripts write summaries. ActiveVision and Retina summaries can be enabled via their respective config files.
 <br>エージェントトレーニングおよび事前トレーニングスクリプトは要約を記述します。 ActiveVisionとRetinaの要約は、それぞれの構成ファイルを介して有効にできます。

# Unit tests <br>ユニットテスト
These tests verify the performance of the provided stubs.
 <br>これらのテストは、提供されたスタブのパフォーマンスを検証します。

## Simple Reinforcement Learning task <br>単純な強化学習タスク
`python train_simple_agent.py simple-v0 configs/simple_env_machine.json configs/simple_agent_model.json`

Example output:
 <br>出力例：
` 71 reward   0.00/  1.87/  4.00 len 389.30 saved tmp/simple/checkpoint_71/checkpoint-71`

The rewards are min/mean/max per epoch.
It should optimize to around 0/4/5.
 <br>報酬は、エポックごとの最小/平均/最大です。約0/4/5に最適化する必要があります。

## Retina <br>網膜
Test the operation of the Retina on an example image with the following command.
The test creates matplotlib plots that are shown in a GUI and saved to file `results.png`.
 <br>次のコマンドを使用して、サンプル画像でRetinaの動作をテストします。このテストでは、GUIに表示され、ファイル `results.png`に保存されるmatplotlibプロットが作成されます。

`python tests/test_retina.py resources/screen_example.jpg`

## Positional Encoding <br>位置エンコーディング
Visualise the function of positional encoding with the following test. The output is an image `positional_encoding.png`.
 <br>次のテストを使用して、位置エンコーディングの機能を視覚化します。出力は画像 `positional_encoding.png`です。

`python tests/positional_encoding.py`
