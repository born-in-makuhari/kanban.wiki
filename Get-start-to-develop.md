osx 10.1x.x

# Steps

- goをインストール
- GOPATHを設定
- kanbanをclone
- 必要なパッケージのインストール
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

### 必要なパッケージのインストール

    # fot test
    go get github.com/onsi/ginkg
    go get github.com/onsi/gomega
    # fot grunt (scss precompile)
    npm install
    bundle install

### 動作確認

    grunt
    go test
    go run main.go # http://localhost:8000で確認

以上
