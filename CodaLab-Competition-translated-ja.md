The CodaLab competition is [here](https://competitions.codalab.org/competitions/29849)
 <br>CodaLabコンペティションは[こちら]（https://competitions.codalab.org/competitions/29849）です。


## Submission Process <br>提出プロセス

### Naming Restrictions <br>命名制限
- The class name `Agent` and filepath `agent/agent.py` class must remain the same <br>クラス名 `Agent`とファイルパス` agent / agent.py`クラスは同じままである必要があります
- The class name `AgentEnv` and filepath `gym_game/envs/agent_env.py` must remain the same <br>クラス名 `AgentEnv`とファイルパス` gym_game / envs / agent_env.py`は同じままである必要があります
- The `model_name` variable passed must be called `agent_model` <br>渡される `model_name`変数は` agent_model`と呼ばれる必要があります
- The `preprocessor_name` variable (if used) must be called `obs_preprocessor` <br>`preprocessor_name`変数（使用する場合）は` obs_preprocessor`と呼ばれる必要があります
- The following configuration filenames should not be changed <br>次の構成ファイル名は変更しないでください
   - `agent_av_pretrained.json`: ensure that you specify your valid checkpoint path here, with the correct configuration <br>`agent_av_pretrained.json`：ここで有効なチェックポイントパスを正しい構成で指定していることを確認してください
   - `agent_env_av.json`
   - `dm2s_env_*.json`: this includes `color`, `position` and `shape` variants <br>`dm2s_env _ *。json`：これには` color`、 `position`、` shape`バリアントが含まれます
   - `m2s_env_*.json`: this includes `color`, `position` and `shape` variants <br>`m2s_env _ *。json`：これには` color`、 `position`、` shape`バリアントが含まれます

### Preparing the Submission <br>提出物の準備
To prepare for submitting your code to CodaLab, ensure that you've met all the naming requirements to ensure that your
model is properly evaluated. It is advisable to remove any unnecessary logs, files or other data that was produced during training, 
in order to reduce the overall size of your submission. For example, TensorBoard events generated during training can be
significantly large in size, as can intermediate model checkpoints.
 <br>コードをCodaLabに送信する準備をするには、モデルが適切に評価されるように、すべての命名要件を満たしていることを確認してください。提出物の全体的なサイズを縮小するために、トレーニング中に生成された不要なログ、ファイル、またはその他のデータを削除することをお勧めします。たとえば、トレーニング中に生成されるTensorBoardイベントは、中間モデルのチェックポイントと同様に、サイズが非常に大きくなる可能性があります。

After cleaning up the submission folder, you can compress its contents into a ZIP file. Ensure that you are archiving the contents of the submission folder, rather than the folder itself. For example, on macOS/Linux, rather than compressing entire `WM_Hackathon` using right-click option then 'Compress', instead change into the folder and select all the files/folders inside then right-click and 'Compress'. This avoids creating an additional parent directory when extracting the archive. Alternatively, see below for a command-line example:
 <br>送信フォルダーをクリーンアップした後、その内容をZIPファイルに圧縮できます。フォルダー自体ではなく、送信フォルダーの内容をアーカイブしていることを確認してください。たとえば、macOS / Linuxでは、右クリックオプションを使用して「WM_Hackathon」全体を圧縮してから「圧縮」するのではなく、フォルダに移動して内部のすべてのファイル/フォルダを選択し、右クリックして「圧縮」します。これにより、アーカイブを抽出するときに追加の親ディレクトリが作成されるのを回避できます。または、コマンドラインの例については、以下を参照してください。

```
cd WM_Hackathon/
zip -r ../submission.zip .
```

Head over to the 'Participate' section in the CodaLab competition, and then to 'Submit / View Results'. Clicking the 'Submit' button will
prompt you to select the submission archive ZIP file. Depending on the size, it may take a few minutes to be submitted and CodaLab does not provide a user friendly visual indication of this.
 <br>CodaLabコンテストの「参加」セクションに移動してから、「結果の送信/表示」に移動します。 [送信]ボタンをクリックすると、送信アーカイブのZIPファイルを選択するように求められます。サイズによっては、送信に数分かかる場合があり、CodaLabはこれをユーザーフレンドリーに視覚的に表示しません。

## Evaluation <br>評価

The evaluation script will import your custom agent model, by importing the `Agent` class, and load the checkpoint specified in `agent_av_pretrained.json`. It will run multiple evaluation runs, one for each mode (color, position, shape) within each game type (Delayed Match to Sample and Match to Sample). The individual run score will be averaged over the 10 trials, and total score will be computed as well.
 <br>評価スクリプトは、 `Agent`クラスをインポートすることでカスタムエージェントモデルをインポートし、` agent_av_pretrained.json`で指定されたチェックポイントをロードします。各ゲームタイプ（サンプルへの一致の遅延およびサンプルへの一致）内のモード（色、位置、形状）ごとに1つずつ、複数の評価実行を実行します。個々の実行スコアは10回の試行にわたって平均され、合計スコアも計算されます。

The evaluation script will run your submission within a Docker container using the [same Docker image](https://github.com/wbap/WM_Hackathon/tree/master/deployment) available in the repository. As such, please ensure that your code works within that environment to ensure that your submission is successful.
 <br>評価スクリプトは、リポジトリで利用可能な[同じDockerイメージ]（https://github.com/wbap/WM_Hackathon/tree/master/deployment）を使用してDockerコンテナー内で送信を実行します。そのため、送信が成功するように、コードがその環境内で機能することを確認してください。
