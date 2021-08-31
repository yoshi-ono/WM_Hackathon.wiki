The Active Vision system is implemented in the ActiveVisionEnv Environment, a base class for the games.
 <br>Active Visionシステムは、ゲームの基本クラスであるActiveVisionEnv環境に実装されています。

The environment emits two images, a small central, high resolution 'foveal' image, and a low resolution, noisy, full screen 'peripheral vision' image. The system is able to direct the 'fovea' (or gaze) to a grid position on the screen. The size of the grid is specified in the config file. The agent should not be able to solve the DM2S game by using the peripheral vision alone - it is not possible to make out the exact shapes, although their location is evident.
 <br>この環境は、中央の小さな高解像度の「中心窩」画像と、低解像度のノイズの多い全画面の「周辺視野」画像の2つの画像を放出します。システムは、「中心窩」（または視線）を画面上のグリッド位置に向けることができます。グリッドのサイズは、構成ファイルで指定されます。エージェントは、周辺視野だけを使用してDM2Sゲームを解決できないようにする必要があります。正確な形状を特定することはできませんが、その場所は明らかです。

An example output from each is shown with a Tensorboard screenshot below (including the full screen image).
 <br>それぞれからの出力例は、以下のTensorboardスクリーンショット（フルスクリーン画像を含む）で示されています。

![Active vision sample](https://github.com/wbap/WM_Hackathon/blob/master/resources/Active%20vision%20sample.png)

It is not enabled for M2S, but is for DM2S and M2L games. It can be enabled via the config files.
 <br>M2Sでは有効になっていませんが、DM2SおよびM2Lゲームでは有効です。構成ファイルを介して有効にすることができます。

M2L is short for the game called MoveToLight (env name = m2l_v0). It is available to show the Active Vision system in operation.
 <br>M2Lは、MoveToLight（env name = m2l_v0）と呼ばれるゲームの略です。動作中のアクティブビジョンシステムを表示できます。

Example commands to play the game manually and with an agent are shown below (using Docker - see Deployment page).
The paths are specific to our machines, so you'll need to modify those when running.
 <br>手動でエージェントを使用してゲームをプレイするコマンドの例を以下に示します（Dockerを使用-デプロイメントページを参照）。パスは当社のマシンに固有であるため、実行時にパスを変更する必要があります。


## Human gameplay of the active vision game <br>アクティブビジョンゲームの人間のゲームプレイ
`python keyboard_agent.py m2l-v0 configs/m2l_av_env.json`

## Run move_to_light (ml2) game with Active Vision <br>Active Visionでmove_to_light（ml2）ゲームを実行する

`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python train_agent.py m2l-v0 configs/m2l_av_env.json configs/agent_env_av.json configs/agent_av.json`


## Pre-train (on m2s) <br>事前トレーニング（m2s）

The pre-trained models are provided in the repo. However, if you want to change the hyperparameters and pre-train you are welcome.
It involves generating input data, then training, as below. 
 <br>事前にトレーニングされたモデルは、リポジトリで提供されます。ただし、ハイパーパラメータを変更して事前トレーニングを行う場合は、大歓迎です。以下のように、入力データを生成してからトレーニングを行います。


### Generate data <br>データを生成する
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python generate.py m2s-v0 configs/m2s_av_env.json 2000 ./data/gen_m2s_av`


### Pre-train fovea <br>トレーニング前の中心窩
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_fovea.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s_av --env-obs-key=fovea --model-file=./data/pretrain_m2s_av/fovea.pt --epochs 7`


### Pre-train peripheral <br>周辺機器の事前トレーニング
`sudo deployment/run-docker.sh ~/agief-remote-run/WM_Hackathon/ ~/agief-remote-run/cerenaut-pt-core/ true python pretrain_visual_cortex.py --config ./configs/pretrain_peripheral.json --env m2s-v0 --env-config ./configs/m2s_av_env.json --env-data-dir=./data/gen_m2s_av --env-obs-key=peripheral --model-file=./data/pretrain_m2s_av/peripheral.pt --epochs 7`


