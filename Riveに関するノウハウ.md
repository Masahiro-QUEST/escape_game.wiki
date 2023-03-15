# アニメーションを再生する方法<br>
## リソースの追加<br>
```
flutter:
  uses-material-design: true
  assets:
    - assets/wattson.riv
    - assets/wattson2.riv
```

## コントローラと再生中かどうかを表すフラグを宣言<br>
```
import 'package:flutter/material.dart';
import 'package:rive/rive.dart';

/// Controller for playback<br>
late RiveAnimationController _controller_jump;
late RiveAnimationController _controller_shake;

/// Is the animation currently playing?
bool _isPlaying = false;
```

## initState内でコントローラの設定<br>
```
@override
  void initState() {
    super.initState();
    _controller_jump = OneShotAnimation(
      'jump',
      autoplay: false,
      onStop: () => setState(() => _isPlaying = false),
      onStart: () => setState(() => _isPlaying = true),
    );
    _controller_shake = OneShotAnimation(
      'shake',
      autoplay: false,
      onStop: () => setState(() => _isPlaying = false),
      onStart: () => setState(() => _isPlaying = true),
    );
  }
```
## ウィジェットとして配置<br>
この時Columnなどに配置する際はExpandedなどで大きさに制約を持たせないと例外を吐く<br>
参考：https://stackoverflow.com/questions/73354608/how-to-add-a-rive-animation-inside-a-column<br>
```
            Expanded(
              child: RiveAnimation.asset(
                'assets/wattson2.riv',
                animations: const [],
                fit: BoxFit.cover,
                controllers: [_controller_jump, _controller_shake],
              ),
            ),`
```
## コントローラのisActiveプロパティにtrueを代入すると再生される<br>
```
  void _incrementCounter() {
    setState(() {
      _counter++;
      if (_counter % 3 == 0) {
        _controller_jump.isActive = true;
      } else {
        _controller_shake.isActive = true;
      }
    });
  }
```
# ステートマシンを使った状態遷移
[参考にしたソースコード](https://github.com/Masahiro-QUEST/escape_game/blob/escape_game/lib/presentation/pages/game_page/escape_me_fourth_stage.dart)
## 嬉しいこと
フラグや、数値でアニメーションをコントロールできる
具体的には、、、
* フラグがTrueの時はアニメーションA、FalseのときはアニメーションBを再生
* 数値が増えるごとにアニメーションが進む（プログレスバーをriveで作る）

## Riveの設定
StateMachineを作ってアニメーションをつなげてく<br>
ポイントはAnyStateでつなぐとどのステートにいてもフラグや数値の影響を与えれる<br>
※フラグの設定は後述<br>
![image](https://user-images.githubusercontent.com/20916694/224995447-18652877-8e1e-4c95-8c7e-aef566b67918.png)<br>

フラグや数値はここから追加する<br>
![image](https://user-images.githubusercontent.com/20916694/224995895-9c390eb0-be6a-429f-8fc0-7db059b9e2ac.png)<br>

追加したフラグ、数値とアニメーションの関連付けは<br>
以下から行う<br>
![image](https://user-images.githubusercontent.com/20916694/224996307-e9055618-796b-423e-ae4b-c12df4b9faf9.png)
![image](https://user-images.githubusercontent.com/20916694/224996346-c1350233-2731-421b-8f9b-158f2d8d0aba.png)<br>
![image](https://user-images.githubusercontent.com/20916694/224998918-8cefccb2-d685-451b-9b23-38bfeb56bb85.png)
![image](https://user-images.githubusercontent.com/20916694/224998974-054fe1c1-28e1-4eae-a59f-c598553e74ee.png)<br>

## Flutterの設定
インポート
```
import 'package:rive/rive.dart';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'dart:async';
```

各種インスタンスの初期化
```
Artboard? _riveArtboard;
StateMachineController? _controller;
SMIInput<bool>? _isCharge;
```

initメソッド内
ポイント
* var controller = StateMachineController.fromArtboard(artboard, 'Door');<br>
→ステートマシンの名称<br>
![image](https://user-images.githubusercontent.com/20916694/225303839-1328549f-482a-4894-ace1-ecd03086c303.png)<br>
* _isCharge = controller.findInput('isCharge');<br>
→フラグの名称<br>
![image](https://user-images.githubusercontent.com/20916694/225303984-f49a3323-457a-400c-ae11-9fcc7631342c.png)<br>

```
  @override
  void initState() {
    super.initState();

    rootBundle.load(Assets.animation.chargeDoor).then(
      (data) async {
        // Load the RiveFile from the binary data.
        final file = RiveFile.import(data);

        // The artboard is the root of the animation and gets drawn in the
        // Rive widget.
        final artboard = file.mainArtboard;
        var controller = StateMachineController.fromArtboard(artboard, 'Door');
        if (controller != null) {
          artboard.addController(controller);
          _isCharge = controller.findInput('isCharge');
        }
        setState(() => _riveArtboard = artboard);
      },
    );
  }
```

Viewの実装
アニメーションと動き確認用ボタンの配置
```
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Skills Machine'),
      ),
      body: Center(
        child: _riveArtboard == null
            ? const SizedBox()
            : Stack(
                children: [
                  Positioned.fill(
                    child: Rive(
                      artboard: _riveArtboard!,
                      fit: BoxFit.cover,
                    ),
                  ),
                  Positioned.fill(
                    bottom: 32,
                    child: Row(
                      mainAxisAlignment: MainAxisAlignment.center,
                      crossAxisAlignment: CrossAxisAlignment.end,
                      children: [
                        ElevatedButton(
                          child: const Text('Charge'),
                          onPressed: () => _isCharge?.value = true,
                        ),
                        const SizedBox(width: 10),
                        ElevatedButton(
                          child: const Text('Discharge'),
                          onPressed: () => _isCharge?.value = false,
                        ),
                      ],
                    ),
                  ),
                ],
              ),
      ),
    );
  }
```



