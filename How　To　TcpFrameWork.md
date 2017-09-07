```
//クライアントの接続を受け付けるためのソケットを作成する
//（ポート番号,最大接続数）
tcpframework::ServerSocket serverS(19132, 5);

//この二つはソケットの準備だと思っておけばよい
serverS.Bind();
serverS.Listen();

//クライアントの接続を待つ（これは非同期ではないので止まる）
//返り値がクライアントへのソケットになる
std::unique_ptr<SendSocket> sendS=serverS.Accept();

//データを受信する（データが来るまで止まる）
//bufに受信したデータが入る（std::moveとか使ってるがこれは本来やってはいけないことをしてるので後で変更するが。）
ByteArray buf;
sendS->Receive(std::move(buf))

//データを送信する。それだけ。
sendS->Send("うわわわわわわｗｗｗｗｗ");

//非同期でデータを受信する
//データを受信したら引数で渡した関数に
//受信したByteArrayと受信バイトサイズを渡して呼び出す
//sendS->ReceiveAsync(関数);
//例を示す
sendS->ReceiveAsync(
        [](ByteArray&& bytes, int byteSize){
                if(byteSize==-1)
                        std::cout<<"受信失敗";
                else
                        std::cout<<"データ受信完了"
　　　　　　　　　　　　　　//falseを返すとReceiveは終了
　　　　　　　　　　　　　　//trueを返すと再び受信を受け付ける
　　　　　　　　　　　　　　return false;
        }
);

	