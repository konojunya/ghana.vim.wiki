基本的にvim scriptで解決して、githubのAPIを叩く部分はvim scriptからhttpを扱ってやるより、RustやGoなどの言語で実装しておいたほうが後からcliに展開とかしやすいのでそうする。
もしcliが欲しくなったらgithubに別でorganizationをもって
- ghana/core
- ghana/ghana.vim
- ghana/cli

みたいな形で持ちたい。ただモチベとしてはvimから操作したいだけなので可能性は割と低い。

ghanaな発音は「ガーナ」
githubの操作なのでgから始めたかったのと、Vim Awesomeに登録されてない名前であることが条件で、これを作っている現在(2021/2/11)がバレンタインが近いのでチョコから連想してガーナ(わかりやすいね)