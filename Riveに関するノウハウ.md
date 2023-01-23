# アニメーションを再生する方法
リソースの追加
`flutter:

  # The following line ensures that the Material Icons font is
  # included with your application, so that you can use the icons in
  # the material Icons class.
  uses-material-design: true
  assets:
    - assets/wattson.riv
    - assets/wattson2.riv`

コントローラと再生中かどうかを表すフラグを宣言
`import 'package:flutter/material.dart';
import 'package:rive/rive.dart';

/// Controller for playback
late RiveAnimationController _controller_jump;
late RiveAnimationController _controller_shake;

/// Is the animation currently playing?
bool _isPlaying = false;`

initState内でコントローラの設定
`@override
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
  }`

ウィジェットとして配置
この時Columnなどに配置する際はExpandedなどで大きさに制約を持たせないと例外を吐く
参考：https://stackoverflow.com/questions/73354608/how-to-add-a-rive-animation-inside-a-column
`            Expanded(
              child: RiveAnimation.asset(
                'assets/wattson2.riv',
                animations: const [],
                fit: BoxFit.cover,
                controllers: [_controller_jump, _controller_shake],
              ),
            ),`

コントローラのisActiveプロパティにtrueを代入すると再生される
`  void _incrementCounter() {
    setState(() {
      // This call to setState tells the Flutter framework that something has
      // changed in this State, which causes it to rerun the build method below
      // so that the display can reflect the updated values. If we changed
      // _counter without calling setState(), then the build method would not be
      // called again, and so nothing would appear to happen.
      _counter++;
      if (_counter % 3 == 0) {
        _controller_jump.isActive = true;
      } else {
        _controller_shake.isActive = true;
      }
    });
  }`