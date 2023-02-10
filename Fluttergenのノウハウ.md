# 怒られるケース
## 1,constで定義したWeget内で使用している<br>
constは定数（再代入不可）を定義するもの。
さらにconstはコンパイル時に評価される、なので他の変数を代入することはできない。
※評価の段階では変数が定義されていないのでエラーとなる
constを削除すればエラーは出ない

```
      child: const Center(
          child: RiveAnimation.asset(Assets.animation.keyVault),
        ),
```
下のように怒られる
```
$AssetsAnimationGen animation
Type: $AssetsAnimationGen

package:escape_from_me/gen/assets.gen.dart

Arguments of a constant creation must be constant expressions.
Try making the argument a valid constant, or use 'new' to call the constructor.dart[const_with_non_constant_argument](https://dart.dev/diagnostics/const_with_non_constant_argument)
A value of type 'Null' can't be assigned to a parameter of type 'String' in a const constructor.
Try using a subtype, or removing the keyword 'const'.dart[const_constructor_param_type_mismatch](https://dart.dev/diagnostics/const_constructor_param_type_mismatch)
```
constを消すと怒られない