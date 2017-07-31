# 「人工知能と脳科学の対照と融合」若手サマースクール 2017

新学術領域[「人工知能と脳科学の対照と融合」若手サマースクール 2017](http://www.brain-ai.jp/jp/summer_school2017/) 
## インストールに必要なもの
- Ubuntu 16.04
- Docker
- git

# OpenAI GymとROS
```sh
uchibe@X260$ git pull https://https://github.com/uchibe/ai-bs-summer17.git
uchibe@X260$ cd ai-bs-summer17
uchibe@ai-bs-summer17$ ./run.sh ros_cpu
```

# Roboschool
Gymではヒューマノイドロボットなどの複雑なダイナミクスを持つ環境も提供していますが，実行するためには[MuJoCo](http://www.mujoco.org/)と呼ばれる有償のライブラリが必要です．[OpenAI Roboschool](https://github.com/openai/roboschool)はMuJoCoの代替となるもので，物理計算エンジンとして[Bullet](http://bulletphysics.org/wordpress/)を使用しています．なおMuJoCoの学生ライセンスは今はフリーとなっていますので，あなたが学生ならMuJoCoを使うのが良いかもしれません．

```sh
uchibe@x260:ai-bs-summer17$ ./run roboschool_cpu
root@x260:~# cd ai-bs-summer17/roboschool
```
Note that uchibe and x260 are my username and hostname, respectively.

Pretrained model
```sh
root@x260:roboschool# python3 $ROBOSCHOOL_PATH/agent_zoo/RoboschoolHumanoidFlagrun_v1_2017jul.py
```

```sh
root@x260:roboschool# python3 $ROBOSCHOOL_PATH/agent_zoo/demo_race2.py
```

```sh
root@x260:roboschool# python3 train_a3c_gym.py 8 --env RoboschoolInvertedPendulum-v1 --arch LSTMGaussian --t-max 50
root@x260:roboschool# python3 train_ddpg_gym.py
```

Pretrained model
```sh
python3 $ROBOSCHOOL_PATH/agent_zoo/RoboschoolHumanoidFlagrun_v1_2017jul.py
```

```sh
python3 $ROBOSCHOOL_PATH/agent_zoo/demo_race2.py
```

### Baselines
[OpenAI Baselines](https://blog.openai.com/openai-baselines-dqn/) is a set of implementations of reinforcement algorithms. In the container, use python3 to run the sample prorams as follows: 
```sh
$ python3 -m baselines.deepq.experiments.train_cartpole
```
Load the model saved in cartpole_model.pkl and visualize the learned policy
```
python3 -m baselines.deepq.experiments.enjoy_cartpole
```
```
python3 -m baselines.deepq.experiments.train_pong
```
```
python3 -m baselines.deepq.experiments.enjoy_pong
```
