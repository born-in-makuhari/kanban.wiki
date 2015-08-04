osx 10.1x.x

# Steps

- goをインストール
- GOPATHを設定
- kanbanをclone
- テストに必要なパッケージのインストール
- 動作確認

# How to

### goをインストール

    brew install go

### GOPATHを設定

    cd ~
    mkdir go
    echo "export GOPATH=\"$(echo ~)/go\"" >> ~/.bashrc
    source ~/.bashrc

### kanbanをclone

    cd $GOPATH
    mkdir -p src/github.com/born-in-makuhari/
    cd src/github.com/born-in-makuhari/
    git clone https://github.com/born-in-makuhari/kanban.git
    cd kanban
    go get

### テストに必要なパッケージのインストール

    go get github.com/onsi/ginkgo
    go get github.com/onsi/gomega

### 動作確認

    go test
    go run main.go # http://localhost:8000で確認

以上
