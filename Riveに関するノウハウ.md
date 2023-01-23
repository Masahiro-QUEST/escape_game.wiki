# アニメーションを再生する方法<br>
## リソースの追加<br>
`flutter:<br>
  uses-material-design: true<br>
  assets:<br>
    - assets/wattson.riv<br>
    - assets/wattson2.riv`<br>

## コントローラと再生中かどうかを表すフラグを宣言<br>
`import 'package:flutter/material.dart';<br>
import 'package:rive/rive.dart';<br>

/// Controller for playback<br>
late RiveAnimationController _controller_jump;<br>
late RiveAnimationController _controller_shake;<br>

/// Is the animation currently playing?<br>
bool _isPlaying = false;`<br>

## initState内でコントローラの設定<br>
`@override<br>
  void initState() {<br>
    super.initState();<br>
    _controller_jump = OneShotAnimation(<br>
      'jump',<br>
      autoplay: false,<br>
      onStop: () => setState(() => _isPlaying = false),<br>
      onStart: () => setState(() => _isPlaying = true),<br>
    );<br>
    _controller_shake = OneShotAnimation(<br>
      'shake',<br>
      autoplay: false,<br>
      onStop: () => setState(() => _isPlaying = false),<br>
      onStart: () => setState(() => _isPlaying = true),<br>
    );<br>
  }`<br>

## ウィジェットとして配置<br>
この時Columnなどに配置する際はExpandedなどで大きさに制約を持たせないと例外を吐く<br>
参考：https://stackoverflow.com/questions/73354608/how-to-add-a-rive-animation-inside-a-column<br><br>
`            Expanded(<br>
              child: RiveAnimation.asset(<br>
                'assets/wattson2.riv',<br>
                animations: const [],<br>
                fit: BoxFit.cover,<br>
                controllers: [_controller_jump, _controller_shake],<br>
              ),<br>
            ),`<br>

## コントローラのisActiveプロパティにtrueを代入すると再生される<br>
`  void _incrementCounter() {<br>
    setState(() {<br>
      // This call to setState tells the Flutter framework that something has<br>
      // changed in this State, which causes it to rerun the build method below<br>
      // so that the display can reflect the updated values. If we changed<br>
      // _counter without calling setState(), then the build method would not be<br>
      // called again, and so nothing would appear to happen.<br>
      _counter++;<br>
      if (_counter % 3 == 0) {<br>
        _controller_jump.isActive = true;<br>
      } else {<br>
        _controller_shake.isActive = true;<br>
      }<br>
    });<br>
  }`<br>