# Reference architecture <br>参照アーキテクチャ
One of the objectives of WBAI and the WBAI Hackathons is to promote the development of functional brain models that exploit knowledge about the architecture of animal brains. We hope this will lead to further discoveries in AI, Machine Learning and computational neuroscience.
 <br>WBAIとWBAIハッカソンの目的の1つは、動物の脳の構造に関する知識を活用する機能的な脳モデルの開発を促進することです。これがAI、機械学習、計算論的神経科学のさらなる発見につながることを願っています。

This hackathon is on the topic of Working Memory (WM). For some introduction to the topic of WM see our [resources](Resources). While the mechanism of working memory has not been completely elucidated, the following might be said:
 <br>このハッカソンは、ワーキングメモリー（WM）のトピックに関するものです。 WMのトピックの概要については、[リソース]（リソース）を参照してください。ワーキングメモリのメカニズムは完全には解明されていませんが、次のように言えます。

* Since working memory is involved in perceptual representation, sensory areas (neocortices other than the frontal area) are involved. The content of working memory (perceptual content of the past) and the present perceptual content must be distinguished within the cortex. <br>作業記憶は知覚表現に関与しているため、感覚領域（前頭領域以外の新皮質）が関与しています。作業記憶の内容（過去の知覚内容）と現在の知覚内容は、皮質内で区別する必要があります。
* Since the working memory is involved in the executive function by definition, the frontal lobe, which is supposed to be involved in the executive function, is involved. <br>定義上、作業記憶は実行機能に関与しているため、実行機能に関与しているはずの前頭葉が関与している。
* Thus, working memory involves a network between the frontal lobe and the sensory cortices. The executive function (frontal lobe) controls the retention and termination of working memory by interacting with the perceptual areas. <br>したがって、作業記憶には、前頭葉と感覚皮質の間のネットワークが含まれます。実行機能（前頭葉）は、知覚領域と相互作用することにより、作業記憶の保持と終了を制御します。

We are planning to provide the following reference architecture for the 5th WBA Hackathon, which modelathon participants are encouraged but not obliged to use. It is not necessary to elaborate all components for the hackathon.
 <br>第5回WBAハッカソンには、次のリファレンスアーキテクチャを提供する予定です。モデルソンの参加者は、このアーキテクチャを使用することをお勧めしますが、使用する義務はありません。ハッカソンのすべてのコンポーネントを詳しく説明する必要はありません。

![Working Memory reference architecture](https://wba-initiative.org/wp-content/uploads/2020/07/2020WBAHackathonArchitecture.png)

# Brain Information Flow Diagram (BIF) <br>脳情報フロー図（BIF）
WBAI proposes the [Brain Information Flow Diagram (BIF)](https://docs.google.com/document/d/1l2C44Lp_Tjz6OgIm5bejcuyjkuaejL1xasRuxQpcXDQ/edit?usp=sharing) as a format for describing and sharing whole brain architecture.  Modelathon participants are requested to submit the model in BIF (spreadsheet format).  The BIF of the reference architecture is found [here](https://docs.google.com/spreadsheets/d/1me_uFe8MNAaMOMMqNKgDoaJ-Dxs8Yf1y1qjSFq2Pj30/edit?usp=sharing).
 <br>WBAIは、脳全体のアーキテクチャを記述および共有するための形式として、[脳情報フロー図（BIF）]（https://docs.google.com/document/d/1l2C44Lp_Tjz6OgIm5bejcuyjkuaejL1xasRuxQpcXDQ/edit?usp=sharing）を提案しています。 Modelathonの参加者は、モデルをBIF（スプレッドシート形式）で提出する必要があります。参照アーキテクチャのBIFは[ここ]（https://docs.google.com/spreadsheets/d/1me_uFe8MNAaMOMMqNKgDoaJ-Dxs8Yf1y1qjSFq2Pj30/edit?usp=sharing）にあります。


# Code Architecture <br>コードアーキテクチャ
The reference architecture above has been implemented in code. A number of frameworks have been used including PyGame for implementing gameplay, RLLib (for Reinforcement Learning) and PyTorch (for Machine Learning models). 
The codebase is illustrated from different perspectives below showing:
 <br>上記のリファレンスアーキテクチャはコードで実装されています。ゲームプレイを実装するためのPyGame、RLLib（強化学習用）、PyTorch（機械学習モデル用）など、多くのフレームワークが使用されています。コードベースは、以下に示すさまざまな観点から示されています。
- Software stack / Inheritance hierarchy <br>ソフトウェアスタック/継承階層
- Architecture diagram <br>アーキテクチャ図

![Inheritance Hierarchy](https://github.com/wbap/WM_Hackathon/blob/master/resources/Inheritance%20hierarchy.png)

![Architecture Diagram](https://github.com/wbap/WM_Hackathon/blob/master/resources/Architecture%20diagram.png)
