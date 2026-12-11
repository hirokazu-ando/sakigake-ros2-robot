# sakigake-ros2-robot

ROS 2 実践コース（ペット型ロボット）で使う、ロボット用の中身の配布場所です。

学生の PC の Docker コンテナで `robot-update` を実行すると、ここの最新の Release から
`robot-bundle.tar.gz` を取ってきて、つないでいるロボットに入れます。SD カードを書き直す必要はありません。

## 中身

- `src/sakigake_robot` … ロボット側のノード（cmd_vel_guard・pet_base など）
- `src/pet_interfaces` … ペット用のサービス・アクションの型
- `zenoh/robot.json5` … PC とロボットをつなぐブリッジの許可リスト
- `host/` … 更新の仕組み（初回の `robot-update` がロボットに入れる）

## 使い方（学生の PC のコンテナの中で）

```
robot-connect <ロボットのIP>
robot-update            # 最新にする（1〜4 分）
robot-update --check    # 版を見るだけ
robot-update --reset    # 元の版に戻す
```

ライセンス: MIT
