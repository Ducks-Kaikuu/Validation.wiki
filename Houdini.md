### ・Renderingが正常に終わらないときの対応方法<br/>
<p>
どうも初期設定時のパスがまずいらしい…。<br/>
環境変数でパスを変えれるので、それで対応可能。<br/>
<br/>
環境設定ファイル（houdini17.5みたいな）の生成場所はシステム環境変数HOUDINI_USER_PREF_DIRで変えられる。<br/>
今回は変数値に<br/>
<br/>
 C:\HoudiniSettings\houdini__HVER__<br/>
<br/>
を設定し、回避。<br/>
環境変数の「変数値」に「houdini__HVER__」と記載すると、そのまま設定すれば勝手に「houdini18.0」などのバージョンありのフォルダ名に変更される。<br/>
<br/>
<br/>
参考URLは<link href="https://medium.com/r21nomi-log/houdini%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E5%BE%8C-%E3%83%AC%E3%83%B3%E3%83%80%E3%83%AA%E3%83%B3%E3%82%B0%E3%81%AB%E5%A4%B1%E6%95%97%E3%81%99%E3%82%8B%E5%95%8F%E9%A1%8C%E3%81%AE%E5%AF%BE%E5%BF%9C-8c83ce22264b">こちら</link><br/>
</p>
<br/>
<br/>
<p>
環境変数の「変数値」に「houdini__HVER__」と記載されているが、そのまま設定すれば勝手に「houdini18.0」などのバージョンありのフォルダ名に変更される。<br/>
</p>