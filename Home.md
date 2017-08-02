# 「人工知能と脳科学の対照と融合」若手サマースクール 2017

新学術領域[「人工知能と脳科学の対照と融合」若手サマースクール 2017](http://www.brain-ai.jp/jp/summer_school2017/)の強化学習のデモに関する情報です．

# OpenAI Gym
強化学習を検証するための環境は整いつつあり，もっとも有名なものの一つにOpenAI [Gym](https://gym.openai.com/)があります．ユーザは容易に振り子の安定化やAtariゲームなどの環境を使って強化学習実験を開始することができます．

# Roboschool
Gymではヒューマノイドロボットなどの複雑なダイナミクスを持つ環境も提供していますが，実行するためには[MuJoCo](http://www.mujoco.org/)と呼ばれる有償のライブラリが必要です．MuJoCoの[学生ライセンスは今はフリー](https://www.roboti.us/license.html)ですが，使用にはいくつか制限があります．

> Available to full-time students for use in personal projects and class work only. The software may not be used as part of employment, or in projects receiving financial support (see license text). Requires school email address.

OpenAI [Roboschool](https://github.com/openai/roboschool)はMuJoCoの代替となるもので，MuJoCoで提供されているものとほぼ同等のロボットシミュレーションが可能です．物理計算エンジンとして[Bullet](http://bulletphysics.org/wordpress/)を使用しています．このデモではRoboschoolがどのようなものかを紹介しつつ，普段見ることのない学習初期の行動がどんなものかを楽しんでください．

使用しているコンピュータのOSがUbuntu 16.04で，すでにgitとdockerをインストールしていれば，すぐにも環境を試すことができます．まずリポジトリをクローンして，シェルスクリプトを実行してください．
```shell-session
$ git pull https://https://github.com/uchibe/ai-bs-summer17.git
$ cd ai-bs-summer17
$ ./run roboschool_cpu
# cd ai-bs-summer17/roboschool
```
ここで$はローカルの一般ユーザのプロンプト，#はdockerのコンテナ内のrootのプロンプトになります．

## Baselines
[Baselines](https://blog.openai.com/openai-baselines-dqn/)はOpenAIによって実装された強化学習アルゴリズムの集合です．Dockerのコンテナ内で学習済みの行動を見たい場合には次のようにします．
```shell-session
# python3 $ROBOSCHOOL_PATH/agent_zoo/RoboschoolHumanoidFlagrun_v1_2017jul.py
# python3 $ROBOSCHOOL_PATH/agent_zoo/demo_race2.py
```
ヒューマノイドロボットが歩くところが見えたでしょうか．

実際に学習するプログラムを実行するためには，公式のサンプルのようにします．
```shell-session
# python3 -m baselines.deepq.experiments.train_cartpole
# python3 -m baselines.deepq.experiments.train_pong
```
CartPoleはすぐに学習できますが，Pongはそれなりに時間がかかります．学習後の結果を見るためのプログラムも提供されていて，
```shell-session
# python3 -m baselines.deepq.experiments.enjoy_cartpole
# python3 -m baselines.deepq.experiments.enjoy_pong
```
とすれば結果を見ることができます．

## ChainerRL
[ChainerRL](https://github.com/chainer/chainerrl)はPFNによって開発された強化アルゴリズムの集合で，Chainerをベースにしています．
たとえばA3Cアルゴリズムを使ってRoboschoolの振り子を安定化させたり，Deep Deterministic Policy Gradient (DDPG)を使ったサンプルは
```shell-session
# python3 train_a3c_gym.py 8 --env RoboschoolInvertedPendulum-v1 --arch LSTMGaussian --t-max 50
# python3 train_ddpg_gym.py
```
とすればよいです．

## Keras-RL
[Keras-RL](https://github.com/matthiasplappert/keras-rl)はMatthias Plappertが開発した強化学習アルゴリズムの集合で，Kerasをベースにしています．

## Rllab
今回はインストールしていませんが，[Rllab](https://github.com/openai/rllab)もPieter Abbeelらのグループが開発した強化学習アルゴリズムの集合です．

# Robot Operating System and Gym
GymとRoboschoolを組み合わせれば多自由度を持つロボットの制御を試すことができますが，現在のRoboschoolではカメラなどの画像情報を使ったシミュレーションは困難なこと，ロボットの外部環境の記述方法が貧弱であるなど，できることの多くは歩行などに限定されているのが現状です．

一方ロボティクスの分野では[Robot Operation System (ROS)](http://wiki.ros.org/)を使った開発が盛んです．ROSはロボット開発を支援するライブラリをツールをまとめたソフトウェアの集合で，[Gazebo](http://gazebosim.org/)を使ったシミュレーションと実際のロボットの制御を（原理的には）意識することなく制御用ソフトウェアを開発できます．

ROSを簡単に使用するためのWebサービスとして[ROS Development Studio](http://www.theconstructsim.com/rds-ros-development-studio/)があり，[Gymを試すための環境](http://www.theconstructsim.com/machine-learning-openai-gym-ros-development-studio-2/)も提供されています．しかし，このサービスは月に50時間しか利用できないため，ROSとGymを使って本格的に勉強するには物足りません．またこのサービスではErle Roboticsが公開している[Gym-Gazebo](https://github.com/erlerobot/gym-gazebo)をベースにしていますが，公開されているDockerfileは今ではイメージ作成にエラーが出ること，ROSのバージョンが古い，など様々な問題があります．

そこでGymとROSを組み合わせたシミュレーションがUbuntu 16.04とROS Kineticの組み合わせでも可能なようにGym-Gazeboを修正しました．Dockerがインストールされていれば自動的にイメージがダウンロードされてコンテナを実行します．

```shell-session
$ ./run.sh ros_cpu
```

まずは1つ目のターミナルでコンテナを起動し，シミュレータを実行します．入力補完が使えるので，`roslaunch myt`の後でTabキーを押してください．

```shell-session
# roslaunch myturtlebot_gazebo myturtle_simplemaze_brick.launch
```

次に二つ目のターミナルを開き，コンテナに入ります．

```shell-session
$ docker exec -it ros_cpu bash
# cd catkin_ws/src/myturtle_gazebo/scripts
# python skeleton.py
```

ロボットの環境を見るためには3番目のターミナルでビューアを起動します．もしローカルに同じバージョンのgazeboをインストールしていればコンテナに入ることなく直接gzclientで環境を見るとことができます．

```shell-session
$ docker exec -it ros_cpu bash
# gzclient
```

最後にロボットから見たカメラ画像を見るためには，コンテナ内でimage_viewを起動します．

```shell-session
$ docker exec -it ros_cpu bash
# rosrun image_view image_view image:=/camera/rgb/image_raw
```

ROS Kineticがローカルにもインストールされていればコンテナに入ることなくimage_viewを利用できます．

# その他
自分で確認したい人は[インストールのページ](Installation)を参考にしてください．