We are planning the 5th WBA Hackathon with the theme of working memory.  Since working memory is necessary for ‘fluid’ cognitive functions such as planning, its realization is one of the important steps toward AGI.
 <br>ワーキングメモリーをテーマにした第5回WBAハッカソンを企画しています。ワーキングメモリは、計画などの「流動的な」認知機能に必要であるため、その実現はAGIに向けた重要なステップの1つです。

# Challenge Overview <br>チャレンジの概要
(Delayed) Match-to-sample (DM2S) tasks will be used. A match-to-sample (MTS) task is a task to find matching figures among distractor figures.
 <br>（遅延）サンプル一致（DM2S）タスクが使用されます。サンプル一致（MTS）タスクは、ディストラクタの図の中から一致する図を見つけるタスクです。

In a delayed MTS task, the original figure is shown, and then hidden, so you have to remember its appearance. Two or more candidates for the matching figure are displayed, and the correct (matching) one must be selected.
 <br>遅延MTSタスクでは、元の図が表示されてから非表示になるため、その外観を覚えておく必要があります。一致する図の候補が2つ以上表示され、正しい（一致する）候補を選択する必要があります。

The correct figure is selected by pressing a button (human player) or generating an action (computer agent).
 <br>ボタンを押す（人間のプレイヤー）か、アクションを生成する（コンピューターエージェント）ことで、正しい数字が選択されます。

A baseline solution will be provided that solves a subset of the challenge in a modular way, enabling participants to further develop the performance, capability, and biological similarity of the solution.
 <br>課題のサブセットをモジュール方式で解決するベースラインソリューションが提供され、参加者はソリューションのパフォーマンス、機能、および生物学的類似性をさらに発展させることができます。

## Sessions <br>セッション
Gameplay in the challenge is organized into Sessions. A session has 3 periods - a Tutoring period, in which the correct logic for the game is demonstrated several times; an inter-period, which signals transition from the Tutoring period, and a Gameplay period, in which the Agent (or human) player must generate the correct actions. 
 <br>チャレンジのゲームプレイはセッションに編成されています。セッションには3つの期間があります。個別指導期間では、ゲームの正しいロジックが数回示されます。個別指導期間からの移行を示す期間と、エージェント（または人間）プレーヤーが正しいアクションを生成する必要があるゲームプレイ期間。

Game rules and logic persist for the duration of one Session only. Each Agent must complete many sessions.
 <br>ゲームのルールとロジックは、1つのセッションの間のみ存続します。各エージェントは多くのセッションを完了する必要があります。

![Flowcharts describing the Hackathon tasks](https://github.com/wbap/WM_Hackathon/blob/master/resources/outline.png?raw=true)

## Phases <br>フェーズ
The challenge is organized as 3 phases:
 <br>チャレンジは3つのフェーズで構成されています。

1. Pretraining. During pretraining, Agents are allowed to slowly (statistically) learn typical features in the environment and how to control their gaze and select actions. However, no rewards are provided. Pretraining must therefore be unsupervised, or self-supervised according to some internal goals. The idea of pretraining is to develop some core capabilities before learning about the actual task. <br>事前トレーニング。事前トレーニング中、エージェントはゆっくりと（統計的に）環境の典型的な機能と、視線を制御してアクションを選択する方法を学習できます。ただし、報酬は提供されません。したがって、事前トレーニングは、いくつかの内部目標に従って、教師なし、または自己教師ありである必要があります。事前トレーニングのアイデアは、実際のタスクについて学習する前に、いくつかのコア機能を開発することです。

2. Training. During training, Agents are provided with Reward signals that indicate the correct response (or not). During this phase, Agents should learn strategies for solving the different game types, and potentially how to detect the current game logic by observing the tutoring actions. <br>トレーニング。トレーニング中、エージェントには正しい応答（またはそうでない）を示す報酬信号が提供されます。このフェーズでは、エージェントはさまざまなゲームタイプを解決するための戦略と、個別指導のアクションを観察することによって現在のゲームロジックを検出する方法を学習する必要があります。

3. Evaluation. In the Evaluation phase the Agent must not permanently learn. Rewards are provided for consistency and performance measurement. However, the Agent can vary its internal state during Sessions, representing temporary or fast learning in response to observed Tutoring or Rewards. <br>評価。評価フェーズでは、エージェントは永続的に学習してはなりません。一貫性とパフォーマンスの測定に対して報酬が提供されます。ただし、エージェントはセッション中に内部状態を変化させることができ、観察された個別指導または報酬に応じて一時的または迅速な学習を表します。

## Objectives <br>目的
The objective is for the Agent to learn to use Working Memory to complete tasks. We envisage that the multi-task scenario presented requires working memory to retain current game rules and - in the delayed tasks - original stimulus figure. The pretraining and training phases are intended to permit lifelong learning of basic visual processing and motor strategies, and then learning to adapt these to a specific task.
 <br>目的は、エージェントが作業メモリーを使用してタスクを完了することを学習することです。提示されたマルチタスクシナリオでは、現在のゲームルールを保持するための作業メモリと、遅延タスクでは元の刺激値が必要であると想定しています。事前トレーニングとトレーニングフェーズは、基本的な視覚処理と運動戦略の生涯学習を可能にし、次にこれらを特定のタスクに適応させることを学ぶことを目的としています。

The agent is assumed to have central and peripheral vision (like human beings). That is, only the central field of vision has high resolution.  In order to recognize a figure precisely, the agent has to capture the figure in the central field.  Note that comparing figures this way requires working memory.
 <br>エージェントは、（人間のように）中枢および周辺視野を持っていると想定されています。つまり、中央の視野だけが高解像度を持っています。人物を正確に認識するために、エージェントは中央のフィールドで人物をキャプチャする必要があります。この方法で図を比較するには、作業メモリーが必要であることに注意してください。

# Task Details <br>タスクの詳細
The screen presented to the Agent is divided into 3 areas. At the top is the Sample area, where the original stimulus figure is displayed. The middle row contains the matching figure and one or more distractor figures. The bottom row contains buttons corresponding to the figures. The correct action is to "press" the button below the matching figure (In the example above, the **shape** of the correct figure is the same as the sample, while the color and orientation may differ. This is because in this session, the task is shape-matching.) Note that an option for "no matching figure" may be added in the hackathon as an additional game type. If the agent responds correctly, it is rewarded (+1). An incorrect answer results in a reward of -1.
 <br>エージェントに表示される画面は、3つの領域に分かれています。上部には、元の刺激図が表示されるサンプル領域があります。中央の行には、一致する図と1つ以上のディストラクタ図が含まれています。下の行には、図に対応するボタンが含まれています。正しいアクションは、一致する図の下のボタンを「押す」ことです（上記の例では、正しい図の**形状**はサンプルと同じですが、色と向きが異なる場合があります。これは、セッションでは、タスクは形状マッチングです。）「マッチングフィギュアなし」のオプションが追加のゲームタイプとしてハッカソンに追加される場合があることに注意してください。エージェントが正しく応答した場合、報酬が与えられます（+1）。間違った答えは-1の報酬になります。

![Screen areas](https://wba-initiative.org/wp-content/uploads/2020/06/2020WBAHackathonTaskView0.png)

In the figure below, the full list of screens displayed are shown with numbers to indicate order. Specifically, the "delayed" task is illustrated, where the original sample is hidden before the choices are displayed. Note that as shown in the Session and Phases diagram above, the Tutoring and Gameplay phases may repeat many times. The delay between each screen may vary, and be up to a couple of seconds. The Agent should function asynchronously with potentially many iterations completed for each screen.
 <br>次の図では、表示される画面の完全なリストが、順序を示す番号とともに示されています。具体的には、「遅延」タスクが示されています。ここでは、選択肢が表示される前に元のサンプルが非表示になっています。上記のセッションとフェーズの図に示されているように、個別指導とゲームプレイのフェーズは何度も繰り返される場合があることに注意してください。各画面間の遅延は異なる場合があり、最大で数秒かかります。エージェントは非同期で機能し、画面ごとに多くの反復が完了する可能性があります。

![Screenshots of typical screens. See text for details.](https://github.com/wbap/WM_Hackathon/blob/master/resources/typical_screens.png?raw=true)

## Possible solutions <br>可能な解決策
There are two possible approaches to this challenge:
 <br>この課題には2つの可能なアプローチがあります。

1. Slowly reinforcement-learning the meta-solution to notice game rules during tutoring and then perform the correct actions as appropriate. <br>ゆっくりと強化する-メタソリューションを学習して、個別指導中にゲームのルールに気づき、必要に応じて正しいアクションを実行します。

2. Few-Shot imitation learning of the correct gameplay (doesn't require rewards). <br>正しいゲームプレイのいくつかのショットの模倣学習（報酬は必要ありません）。

## Variables <br>変数
There are six game types, i.e., delayed or non-delayed (2 types) × 3 types of features to be attended (colors, shapes, and bar positions) (see figure for example bar positions).
 <br>ゲームには、遅延または非遅延（2種類）×3種類の機能（色、形、バーの位置）の6種類があります（バーの位置などの図を参照）。

Operations such as rotation and expansion may be applied to the figures to be compared (invariant object identification). In the delayed match-to-sample task, the judgment must be done after the reference figure disappears from the screen. Given a new task set, the agent is to learn which features should be attended from a few example answers presented before working on the task (few-shot imitative rule learning, although a slowly reinforcement learning approach is also viable).
 <br>回転や拡張などの操作は、比較する図に適用できます（不変のオブジェクト識別）。遅延サンプル一致タスクでは、参照図が画面から消えた後に判断を行う必要があります。新しいタスクセットが与えられた場合、エージェントは、タスクに取り組む前に提示されたいくつかの回答例から、どの機能に参加する必要があるかを学習します（ゆっくりと強化する学習アプローチも実行可能ですが、数ショットの模倣ルール学習）。

### Delayed vs. Non-Delayed <br>遅延vs.非遅延
Delayed matching to sample task: The agent has to remember the sample to match the target that appears after the sample disappears. 
 <br>サンプルタスクへのマッチングの遅延：エージェントは、サンプルが消えた後に表示されるターゲットと一致するようにサンプルを記憶する必要があります。

Non-delayed matching to sample task: When the agent matches the sample to the target, the sample is present. While this is easier than delayed tasks, the agent still has to remember the sample figure as it moves its gaze from the sample to the target.
 <br>サンプルタスクへの遅延なしのマッチング：エージェントがサンプルをターゲットにマッチングすると、サンプルが存在します。これは遅延タスクよりも簡単ですが、エージェントは視線をサンプルからターゲットに移動するときに、サンプルの図を覚えておく必要があります。

### Attribute variants <br>属性バリアント
The attribute that determines a correct "match" to the sample figure varies between Sessions. In each Session, one attribute should be used to match the original sample. This attribute can be discovered during Tutoring.
 <br>サンプル図との正しい「一致」を決定する属性は、セッションによって異なります。各セッションでは、元のサンプルと一致させるために1つの属性を使用する必要があります。この属性は、個別指導中に発見できます。

* Colors: The agent is to attend the color of the sample and ignores other features. The figure in the correct target may differ in its shape, size, and orientation from the sample figure. There will be 4 colors:  Light Blue, Light Green, Yellow, Pink. <br>色：エージェントはサンプルの色に注意を払い、他の機能を無視します。正しいターゲットの図は、サンプルの図とは形状、サイズ、向きが異なる場合があります。ライトブルー、ライトグリーン、イエロー、ピンクの4色をご用意しました。
* Shapes: The agent is to attend the shape of the sample and ignores other features.  The figure in the correct target may differ in its color, size, and orientation from the sample figure. There will be 5 shapes: Barred_Ring, Triangle, Crescent, Heart, Pentagon. <br>形状：エージェントはサンプルの形状に注意を払い、他の機能を無視します。正しいターゲットの図は、サンプルの図とは色、サイズ、向きが異なる場合があります。 Barred_Ring、Triangle、Crescent、Heart、Pentagonの5つの形状があります。
* Transformations (×3). No transformation, size reduction, orientation change (+/-45°) <br>変換（×3）。変形なし、サイズ縮小、方向変更（+/- 45°）
* Bar positions: The agent is to attend the position of the bar in the sample and ignores other features. The figure in the correct target may differ in its shape, color, size, and orientation from the sample figure (it is to test the cognition of where the figure is placed). There will be 4 positions (see figure below): <br>バーの位置：エージェントはサンプル内のバーの位置に注意を払い、他の機能を無視します。正しいターゲットの図は、サンプルの図とは形状、色、サイズ、向きが異なる場合があります（図が配置されている場所の認識をテストするためです）。 4つのポジションがあります（下の図を参照）：

![Varying stimuli positions](https://github.com/wbap/WM_Hackathon/blob/master/resources/stimuli%20positions.png?raw=true)

## Scoring Details <br>スコアリングの詳細
Each task has ten runs to use the average score.  
 <br>各タスクには、平均スコアを使用するための10回の実行があります。
* Non-delayed shape: 60 points total <br>遅延のない形状：合計60ポイント
* Non-delayed color: 20 points total <br>遅延のない色：合計20ポイント
* Non-delayed bar position: 20 points total <br>遅延のないバーの位置：合計20ポイント
* Delayed shape: 120 points total <br>遅延形状：合計120ポイント
* Delayed color: 40 points total <br>遅延色：合計40ポイント
* Delayed bar position: 40 points total <br>遅延バー位置：合計40ポイント

Total score: 300 points total  
 <br>合計スコア：合計300ポイント

# Active vision system <br>アクティブビジョンシステム
The agent is will implement to have central and peripheral vision (like human beings). That is, only the central field of vision has high resolution. In order to recognize the figures precisely, the agent has to capture the figure in the central field. Comparing figures this way requires working memory. In addition the Agent must have motor strategies (optionally pre-trained) to explore the full screen and find the figures that are relevant to the task. 
 <br>エージェントは、（人間のように）中心視野と周辺視野を持つように実装されます。つまり、中央の視野だけが高解像度を持っています。数字を正確に認識するために、エージェントは中央のフィールドで数字をキャプチャする必要があります。この方法で数値を比較するには、作業メモリーが必要です。さらに、エージェントは、全画面を探索し、タスクに関連する図を見つけるために、運動戦略（オプションで事前トレーニング済み）を持っている必要があります。

The figure below shows a mockup of typical vision sensor data as captured by the Agent.
 <br>次の図は、エージェントによってキャプチャされた典型的な視覚センサーデータのモックアップを示しています。

![Mockup of views obtained by agent with foveated vision system. The agent controls the gaze position.](https://github.com/wbap/WM_Hackathon/blob/master/resources/active_vision.png?raw=true)

In the non-delayed sample matching task, even though the sample figure is presented during the selection of a target, WM is still required as the agent has to retain information during gaze shifting to the candidate matches.
 <br>遅延のないサンプルマッチングタスクでは、ターゲットの選択中にサンプルの図が表示されますが、エージェントは候補のマッチへの注視シフト中に情報を保持する必要があるため、WMが必要です。

Gaze control strategies are an important aspect of the challenge. Studies of human gaze behaviour show that it is highly task dependent (see figure below, from [Wikipedia, citing a study by Yarbus (1967)](https://en.wikipedia.org/wiki/Eye_tracking#/media/File:Yarbus_The_Visitor.jpg)). This implies higher cognitive functions influence gaze behaviour.
 <br>視線制御戦略は、課題の重要な側面です。人間の視線行動の研究は、それがタスクに大きく依存していることを示しています（[Wikipedia、Yarbus（1967）による研究を引用]（https://en.wikipedia.org/wiki/Eye_tracking#/media/File： Yarbus_The_Visitor.jpg））。これは、より高い認知機能が視線行動に影響を与えることを意味します。

![Effect of intent on gaze control. From Yarbus, 1967](https://upload.wikimedia.org/wikipedia/commons/d/d2/Yarbus_The_Visitor.jpg)


