# RECore Library 概要

RECore Libraryは、RECoreの各種機能のためのライブラリです。
ライブラリは以下で構成されています。

- RECoreMotorDriverLibrary

  - モータードライバーライブラリ

- RECoreLSM6Library

  - 内蔵しているIMU(LSM6)のライブラリ

- RECoreAuxFuncLibrary

  - 内蔵している補助機能(電源電圧測定など)

# ライブラリの宣言

ライブラリは以下のincludeと宣言で呼び出し可能です。

`#include <RECoreLibrary.h>`

`RECoreLibrary recore`

# ライブラリAPI

## RECoreMotorDriverLibrary

モータードライバー関連のライブラリです。

- `void RECoreMotorDriverLibrary::setMotorType(uint8_t set_driver_unit, uint8_t set_motor_type_num, uint16_t stm_steps = 200)`
  
  モーター種別を設定します。
  
  `set_driver_unit` 設定するドライバーユニットを指定します。
  > `MOTOR_UNIT_A`または0でユニットAを、`MOTOR_UNIT_B`または1でユニットBを指定します。
  
  `set_motor_type_num` 設定するモータータイプを指定します。
  >`SINGLE_DC`または0 シングルモードを指定します。`PARALLEL_DC`または1 パラレルモードを指定します。STEPPING`または2 ステッピングモードを指定します。
  
  `stm_steps` ステッピングモーターの、一回転あたりのステップ数を指定します。**ステッピングモーターを指定したときのみ使用します。**
  
  指定しなかった場合200ステップが自動で適用されます。
  
  <br>
  
  **例:シングルモードで設定する場合。**
  
  `setMotorType(MOTOR_UNIT_A,SINGLE_DC);`

<br>

- `void RECoreMotorDriverLibrary::setMotorCurrent(uint16_t set_motor_current)`

  モータードライバーの電流制限値を設定します。**この設定は全ユニット共通です。**

  `set_motor_current` 電流制限の設定値を**mA**で指定します。  
  
  <br>
  
  **例:電流制限値を500mAで設定する場合**

  `setMotorCurrent(500);`

<br>

- `void RECoreMotorDriverLibrary::setBrakeMode(uint8_t set_motor_num, uint8_t set_brake_type)`

  モータードライバーのブレーキモードを設定します。通常は自動でブレーキモードが設定されています。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

  `set_brake_type` ブレーキモードを指定します。
  ​  >`COAST`または0 で「滑走モード」を設定します。
    ​>`BRAKE`または1 で「ブレーキモード」を設定します。

<br>

- `void RECoreMotorDriverLibrary::setMotorSpeed(uint8_t set_motor_num, float set_motor_speed)`

  モーターの回転スピードの設定を行い、モーターを回転させます。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

  `set_motor_speed` 回転速度を1.0 ～ 0 ～ -1.0の範囲で指定します。
  >正の値で正転方向に、負の値で逆転方向に電流を流します。

<br>

- `void RECoreMotorDriverLibrary::setDrivePwm(uint8_t set_motor_num, int set_drive_pwm)`

  モーターの回転スピードを、整数で指定し、モーターを回転させます。ArduinoのAnalogWriteで記述する方法に近い関数です。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

  `set_drive_pwm` 回転速度を255 ～ 0 ～ -255で指定します。
  >正の値で正転方向に、負の値で逆転方向に電流を流します。

<br>

- `void RECoreMotorDriverLibrary::presetMotorSpeed(uint8_t set_motor_num, float set_motor_speed)`

  回転速度の指定のみを行い、モーターの回転を行わない関数です。

  後述する`runMotor`関数で回転を行います。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

  `set_motor_speed` 回転速度を1.0 ～ 0 ～ -1.0の範囲で指定します。
  >正の値で正転方向に、負の値で逆転方向に電流を流します。

<br>

- `void RECoreMotorDriverLibrary::presetDrivePwm(uint8_t set_motor_num, int set_drive_pwm)`

  回転速度の指定のみを行い、モーターの回転を行わない関数です。

  回転速度の指定が整数である点に注意してください。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

  `set_drive_pwm` 回転速度を255 ～ 0 ～ -255で指定します。
  >正の値で正転方向に、負の値で逆転方向に電流を流します。

<br>

- `void RECoreMotorDriverLibrary::setSteppingSpeed(uint8_t set_driver_unit, uint16_t set_motor_speed, bool dir)`
  
  ステッピングモードで使用します。

  ステッピングモーターの回転速度を指定し、モーターを回転させる関数です。モーターは指定した速度で回転し続けます。
  **ノンブロッキングで動作します。**

  `set_driver_unit` 回転数を設定したいモーターを指定します。
  >`MOTOR_UNIT_A`または0でユニットAを、`MOTOR_UNIT_B`または1でユニットBを指定します。

  `set_motor_speed`モーターの回転速度を指定します。
  >回転速度をmin<sup>-1</sup>(rpm)で指定します。

  `dir`モーターの回転方向を`Ture`または`False`で指定します。

<br>

- `void RECoreMotorDriverLibrary::setSteppingSteps(uint8_t set_driver_unit, uint16_t set_motor_speed, int32_t set_step_count)`

  ステッピングモードで使用します。

  ステッピングモーターの回転速度と、ステップ数を指定します。モーターは指定したステップ数回転すると停止します。
  **ノンブロッキングで動作します。**

  `set_driver_unit` 回転数を設定したいモーターを指定します。
  >`MOTOR_UNIT_A`または0でユニットAを、`MOTOR_UNIT_B`または1でユニットBを指定します。

  `set_motor_speed` モーターの回転速度を指定します。
  >回転速度をmin<sup>-1</sup>(rpm)で指定します。

  `set_step_count`  回転させたいステップ数を指定します。
  >ステップ数を指定します。正の値を指定すると正回転し、負の値を指定すると逆回転します。

<br>

- `void RECoreMotorDriverLibrary::runMotor(uint8_t set_motor_num = 0)`

  モーターを回転させます。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

<br>

- `void RECoreMotorDriverLibrary::stopMotor(uint8_t set_motor_num = 0)`

  モーターを停止させます。

  シングル・パラレルモードのみ使用できます。

  `set_motor_num` 設定したいモーター番号を0～3で指定します。

<br>

- `bool RECoreMotorDriverLibrary::getMotorFault()`

  モータードライバーの保護機能ステータスを取得します。すべてのモータードライバーのステータスが共通で取得されます。

  `True` モータードライバーは正常です。

  `Fault` モータードライバーで何らかの異常が発生しています。

<br>

- `void RECoreMotorDriverLibrary::setSleep(bool pin_state)`

  モータードライバーのスリープ状態を設定します。

  `pin_state` 状態を`Ture`または`False`で設定します。
