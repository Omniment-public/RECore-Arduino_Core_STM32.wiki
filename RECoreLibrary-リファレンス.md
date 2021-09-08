# RECore Library 概要

RECore Libraryは、RECoreの各種機能のためのライブラリです。
ライブラリは以下で構成されています。

- RECoreMotorDriverLibrary
   - モータードライバーライブラリ
- RECoreLSM6Library
   - 内蔵しているIMU(LSM6)のライブラリ
- RECoreAuxFuncLibrary
   - 内蔵している補助機能(電源電圧測定など)

ライブラリは以下のincludeと宣言で呼び出し可能です。

`#include <RECoreLibrary.h>`

`RECoreLibrary recore`

# RECoreMotorDriverLibrary

モータードライバー関連のライブラリです
