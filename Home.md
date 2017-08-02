# 「人工知能と脳科学の対照と融合」若手サマースクール 2017

新学術領域[「人工知能と脳科学の対照と融合」若手サマースクール 2017](http://www.brain-ai.jp/jp/summer_school2017/)の強化学習のデモに関する情報です． [インストール](Installation)

# OpenAI GymとROS
[Robot Operation System (ROS)](http://wiki.ros.org/)はロボット開発を支援するライブラリをツールをまとめたソフトウェアの集合です．ROSを簡単に使用するためのWebサービスとして[ROS Development Studio](http://www.theconstructsim.com/rds-ros-development-studio/)があり，[Gymを試すための環境](http://www.theconstructsim.com/machine-learning-openai-gym-ros-development-studio-2/)も提供されています．

```shell-session
$ git pull https://https://github.com/uchibe/ai-bs-summer17.git
$ cd ai-bs-summer17
$ ./run.sh ros_cpu
```

Dockerがインストールされていれば自動的にイメージがダウンロードされてコンテナを実行します．

```shell-session
# roslaunch myturtlebot_gazebo myturtle_simplemaze_brick.launch
```
```shell-session
$ docker exec -it ros_cpu bash
# cd catkin_ws/src/myturtle_gazebo/scripts
# python skeleton.py
```

ロボットの環境を見るためには3番目のターミナルでビューアを起動します．

```shell-session
# gzclient
```

もしローカルに同じバージョンのgazeboをインストールしていればコンテナに入ることなく直接gzclientで環境を見るとことができます．

```shell-session:Terminal4
# rosrun image_view image_view image:=/camera/rgb/image_raw
```


# Roboschool
Gymではヒューマノイドロボットなどの複雑なダイナミクスを持つ環境も提供していますが，実行するためには[MuJoCo](http://www.mujoco.org/)と呼ばれる有償のライブラリが必要です．[OpenAI Roboschool](https://github.com/openai/roboschool)はMuJoCoの代替となるもので，物理計算エンジンとして[Bullet](http://bulletphysics.org/wordpress/)を使用しています．なおMuJoCoの[学生ライセンスは今はフリー](https://www.roboti.us/license.html)となっていますので，あなたが学生ならMuJoCoを使うのが良いかもしれません．

```shell-session
$ ./run roboschool_cpu
# cd ai-bs-summer17/roboschool
```
Note that uchibe and x260 are my username and hostname, respectively.




### Baselines
[Baselines](https://blog.openai.com/openai-baselines-dqn/)はOpenAIによって実装された強化学習アルゴリズムの集合です．Dockerのコンテナ内で学習済みの行動を見たい場合には次のようにします．

```shell-session
# python3 $ROBOSCHOOL_PATH/agent_zoo/RoboschoolHumanoidFlagrun_v1_2017jul.py
# python3 $ROBOSCHOOL_PATH/agent_zoo/demo_race2.py
```


```shell-session
# python3 -m baselines.deepq.experiments.train_cartpole
```
Load the model saved in cartpole_model.pkl and visualize the learned policy
```shell-session
# python3 -m baselines.deepq.experiments.enjoy_cartpole
```
```sheell-session
# python3 -m baselines.deepq.experiments.train_pong
```
```shell-session
# python3 -m baselines.deepq.experiments.enjoy_pong
```

### ChainerRL

```shell-session
# python3 train_a3c_gym.py 8 --env RoboschoolInvertedPendulum-v1 --arch LSTMGaussian --t-max 50
# python3 train_ddpg_gym.py
```

### Keras-RL
