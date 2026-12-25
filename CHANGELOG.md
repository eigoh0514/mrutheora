# mrutheora.dll 変更の履歴

Copyright (C) ALC Software Laboratory. All rights reserved.

## v1.5.0.0 (2026-12-26)

前の版: v1.4.0.0（2026-12-20 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.5.0.0 に変更。<br>（LUMINA Engine 1.5.0 にそろえた。Theora_GetVersionString・TheoraEncoder_GetVersionが返す版の文字の数も 1.5.0.0 になる）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.4.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.4.0.0 の物のままです。1.4.0.0 の見本の exe で 1.5.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.4.0.0 (2026-12-20)

前の版: v1.3.0.0（2026-12-19 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.4.0.0 に変更。<br>（LUMINA Engine 1.4.0 にそろえた。Theora_GetVersionString・TheoraEncoder_GetVersionが返す版の文字の数も 1.4.0.0 になる）
- html\LICENSE.txt・LICENSE.html に、使っている外のライブラリ（libtheora・libvorbis・libogg）のライセンスの全文と、libtheora の On2 Technologies の特許についての声明を入れた。<br>（前は LICENSE.txt に全文が無く、LICENSE.html も libtheora の免責の文が途中までで、libvorbis・libogg は著作権の行だけだった）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.3.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.3.0.0 の物のままです。1.3.0.0 の見本の exe で 1.4.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.3.0.0 (2026-12-19)

前の版: v1.2.0.0（2026-12-13 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.3.0.0 に変更。<br>（LUMINA Engine 1.3.0 にそろえた。Theora_GetVersionString・TheoraEncoder_GetVersionが返す版の文字の数も 1.3.0.0 になる）

### 今までの使い方のままで動くか

- 関数の名前・引数・戻り値の型・序数は 1.2.0.0 と同じです。公開 C API ヘッダ（sample\include）は変えていません。
- 見本の exe（bin）は 1.2.0.0 の物のままです。1.2.0.0 の見本の exe で 1.3.0.0 の DLL を読み込めることを確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.2.0.0 (2026-12-13)

前の版: v1.1.0.0（2026-11-28 公開）

### 機能追加・改良等の項目

- コピー先のバッファのバイト数も受け取ってフレームをコピーする関数を追加。<br>Theora_CopyCurrentFrameBgra32Cap・Theora_CopyCurrentFrameYuv420Cap<br>（コピーする直前のフレームの大きさで収まらない時は、何も書かずに FALSE を返す。<br>Cap の付かない Theora_CopyCurrentFrameBgra32・Theora_CopyCurrentFrameYuv420 も今までどおり使える）
- LUMINA のプラグインの共通の関数 LuminaPlugin_GetInfo() を追加。<br>（DLL の名前 "mrutheora"・種類 "mru"・版を返す。版を確かめたい時に使う物で、ふつうは呼ばなくてよい）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.2.0.0 に変更。<br>（LUMINA Engine 1.2.0 にそろえた。Theora_GetVersionString・TheoraEncoder_GetVersion が返す版の文字の数も 1.2.0.0 になる）
- 起動時に結ぶ Windows の DLL を、System32 からだけ探すようにした。<br>（呼び出し元の EXE と同じフォルダーに同じ名前の DLL を置かれても読まない）
- 公開 C API ヘッダ（sample\include\TheoraDllExports.h）に、上の 3 つの関数と、<br>Theora_SetColorSpace・Theora_GetColorSpace・TheoraEncoder_PollPacket の宣言を足した。
- 見本の exe（bin の mrutheora_sample.exe）を作り直した。<br>（LuminaPlugin_GetInfo で読んだ DLL の名前と版も出すようにした。sample\src の mrutheora_sample.cpp）

### バグ修正等の項目

- Theora_GetColorSpace・Theora_SetColorSpace・TheoraEncoder_PollPacket が C++ の名前で書き出されていて、<br>GetProcAddress で名前から取得できなかったのを修正。<br>（1.1.0.0 の既知の不具合。C の名前で書き出す）
- 終わりの印が無いまま途中で切れた .ogv を再生すると、ファイルの終わりに着いても動画が終わらないことがあったのを修正。<br>（切れた所を終わりとして扱う。ループの時は頭へ戻る）
- 音を鳴らす準備で、呼び出し元のスレッドが別の形で COM を初期化していた時に、COM の解除を 1 回多く呼んでいたのを修正。
- Theora_LoadFile に NULL のパスを渡すと落ちることがあったのを修正。<br>（FALSE を返す）

### 今までの使い方のままで動くか

- 1.1.0.0 にあった C の名前の関数は、名前・引数・戻り値の型がすべてそのままです。
- 関数を足したため、序数（番号）は 1.1.0.0 から変わっています。関数は名前で取得してください。
- C++ の名前（?Theora_SetColorSpace@@... など）では取得できなくなりました。
- 1.1.0.0 の見本の exe を 1.2.0.0 の DLL で動かして確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.1.0.0 (2026-11-28)

前の版: v1.0.2.0（2026-10-25 公開）

### 仕様変更等の項目

- バージョン情報（ファイルの版・製品の版）を 1.1.0.0 に変更。<br>（LUMINA Engine 1.1.0 にそろえた。エンジンに入っている mrutheora.dll と同じ物。動画の再生・エンコードの動きは 1.0.2.0 と同じ）
- 見本の exe（bin の \*_sample.exe）を Visual Studio 2026 で作り直した。<br>（前の exe に入っていた、作った PC のフォルダーの名前を外した。見本の exe には Visual C++ 再頒布可能パッケージ（x64・最新版）が必要）

### バグ修正等の項目

- Theora_GetVersionString・TheoraEncoder_GetVersion が DLL の版と違う "1.0.2.0" を返していたのを修正。<br>（"mrutheora 1.1.0.0"・"mrutheora encoder 1.1.0.0" を返す。文字の形は同じで、数だけ変わる）
- 見本の exe で、日本語を含む行（DLL の版の文字・ビルド情報など）が途中で切れて出ていたのを修正。<br>（見本のソースで、wmain の頭で setlocale(LC_ALL, "") を呼び、wchar_t の文字を %ls で出すようにした。sample\src の \*_sample.cpp）

### 説明書の修正

- LICENSE のライブラリの版を、同梱の物に合わせた。<br>（libtheora は 1.1.x と書いていたが、1.0.2.0 から同梱は 1.2.0。libvorbis 1.3.7・libogg 1.3.5）
- 使用許諾（LICENSE）の文言を、LUMINA Engine 本体の利用条件と同じ呼び方にそろえた。<br>（「作者」→「当方」、「ユーザー」→「本 DLL を使う方」など。許諾・禁止・免責の中身は変えていない。同梱ライブラリのライセンス文はそのまま）

### 既知の不具合

- Theora_GetColorSpace・Theora_SetColorSpace・TheoraEncoder_PollPacket は C++ の名前で書き出されているため、GetProcAddress で名前から取得できません。<br>（1.0.0.0 から同じ。説明書には載せていません）

### 今までの使い方のままで動くか

- 1.0.2.0 にあった関数は、名前・引数・戻り値の型・序数がすべてそのままです。<br>（追加・削除した関数はありません）
- 公開 C API ヘッダ（sample\include\TheoraDllExports.h）は 1.0.2.0 と同じです。
- 1.0.2.0 の見本の exe を 1.1.0.0 の DLL で動かして確認しました。
- DLL は x64 のみです。C ランタイムは静的リンクのままです。

## v1.0.2.0 (2026-10-25)

前の版: v1.0.0.0（2026-03-20 公開）

### 機能追加・改良等の項目

- 大きなファイルの一部分（base から size バイト）を 1 本の OGV として読み込む関数 Theora_LoadFileRange(h, path, base, size) を追加。（base=0・size=0 なら Theora_LoadFile と同じ）
- 複数の動画を先に読み込んでおけるようにした。（音声デバイスの確保を Theora_LoadFile から Theora_Start へ移したため、読み込んだだけのプレイヤー同士が装置を取り合わない）

### 仕様変更等の項目

- C ランタイムを静的リンクに変更。別途 Visual C++ 再頒布可能パッケージを入れなくても動作するようにした。
- バージョン情報の説明・製品名を LUMINA Engine のものに変更。Theora_GetVersionString は "mrutheora 1.0.2.0" を返す。

### バグ修正等の項目

- 索引の無いファイルで、Theora_GetDurationMs が 0 を返していたのを修正。（ファイルの終わりから長さを求める）
- Theora_SeekMs が効かないことがあったのを修正。（キーフレームから読み直す）
- シーク後に映像と音がずれていたのを修正。（音の溜めを捨て、時計を飛び先に合わせる）
- シーク後に映像が崩れることがあったのを修正。
- ループで先頭に戻るときに、音声の位置をまちがえて渡していたのを修正。

### 説明書の修正

- Theora_AddCuePoint の引数を (h, ms, id) から実際の (h, ms, cb, user) に修正。
- TheoraEncoder_GetVersion・Theora_GetBuildInfo が返す内容の説明を修正。
- 載っていなかった関数（GetLastError・GetFrameIndex・エンコーダの GetHeaders / Flush / FreeBuffer / GetGranuleShift）を追加。

### 既知の不具合

- Theora_GetColorSpace・Theora_SetColorSpace・TheoraEncoder_PollPacket は C++ の名前で書き出されているため、GetProcAddress で名前から取得できません。（1.0.0.0 から同じ。説明書には載せていません）

### 今までの使い方のままで動くか

- 1.0.0.0 にあった関数は、名前・引数・戻り値の型がすべてそのままです。（追加のみ。削除した関数・形を変えた関数はありません）
- GetProcAddress で名前から取得する使い方（見本と同じ使い方）は、そのまま動作します。1.0.0.0 の見本の exe を 1.0.2.0 の DLL で動かして確認しました。
- 関数の並び（序数）は名前の順のため、追加した関数より後ろの序数がずれています。序数で取得している場合だけ、取得し直しが必要です。
- DLL は x64 のみです。（1.0.0.0 も x64 のみでした。説明書の「x86」の記述を修正）

## v1.0.0.0 (2026-03-20)

- 初版公開。

ALC Software Laboratory
