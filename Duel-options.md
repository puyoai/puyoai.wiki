# duel/duel のオプション

duel/duel はいくつかの環境変数が使えます。

    $ PUYO_REALTIME=1 ./duel/duel cpu/hamaji/lps.sh cpu/sample/run.sh

など

## PUYO_REALTIME=1

30FPS で実行します。

## PUYO_DELAY_DOUBLE_NEXT=1

実機同様、ネクネクが見えるタイミングが操作可能になった少し後になります。

## PUYO_SEED=1231

乱数シードを指定します。 glog が使われている場合、 /tmp/duel.INFO に試合ごとの seed が記録されているはずです。

## PUYO_SEQ=444444

赤赤を最初に3連続で降らせます。全消しが取れるかのチェックなどに便利。 glog がある場合、 /tmp/duel.INFO の Puyo sequence= という行に記録されています。

## PUYO_NUM_DUEL=10

10試合します。

## PUYO_NUM_WIN=10

10本先取をします。

## PUYO_GUI=0

SDL が使われている場合でも、 GUI を出しません。

## PUYO_COMMENTATOR=0

GUI つきの場合に、回りの枠を出さないので高速です。
