# Go プロジェクトにおける開発ツール管理の指示書

## 概要

Go 1.21以降のtoolchain機能を活用して、開発ツールのインストールと管理を効率化する方法を説明する。この手法により、チーム開発での環境統一、CI/CDでの再現性確保、インストール済みツールの無駄な再処理回避が実現できる。

## 基本原則

- **バージョン固定**: `go.mod`でツールのバージョンを管理
- **再現性**: チーム全員が同じバージョンのツールを使用
- **効率性**: 既にインストール済みのツールは処理をスキップ
- **透明性**: 必要なツールが明確に可視化される

## 実装手順

### 1. tools.goファイルの作成

プロジェクトルートに以下のファイルを作成する：

```go
//go:build tools
// +build tools

package tools

import (
	_ "golang.org/x/tools/cmd/goimports"
	_ "github.com/golangci/golangci-lint/cmd/golangci-lint"
	_ "github.com/air-verse/air"
	// 必要に応じて他のツールを追加
)

//go:generate sh -c "go list -f '{{range .Imports}}{{.}}{{\"\\n\"}}{{end}}' . | xargs -I {} go install {}"
```

**重要なポイント**：
- `//go:build tools` により通常のビルドから除外
- `_ import` で依存関係のみ宣言
- `//go:generate` でインポートされたツールを自動インストール

### 2. go.modの更新

```bash
# ツールの依存関係を追加
go mod tidy
```

これにより `go.mod` に以下のような依存関係が自動追加される：

```go
require (
    golang.org/x/tools v0.15.0 // indirect
    github.com/golangci/golangci-lint v1.55.2 // indirect
    github.com/air-verse/air v1.49.0 // indirect
)
```

### 3. Makefileの設定

#### 基本的なMakefile

```makefile
.PHONY: tools
tools:
	@echo "Installing development tools..."
	@go generate -tags tools ./tools.go

.PHONY: tools-update
tools-update:
	@echo "Updating tools to latest versions..."
	@go get -u -tags tools ./...
	@go mod tidy
	@$(MAKE) tools

.PHONY: dep
dep: tools

.PHONY: test
test: dep
	go test ./...

.PHONY: lint
lint: dep
	golangci-lint run

.PHONY: fmt
fmt: dep
	goimports -w .

.PHONY: clean
clean:
	go clean -cache -modcache -testcache
```

#### プロジェクト専用バイナリ管理（推奨）

```makefile
# プロジェクト専用のbinディレクトリ
TOOLS_BIN := $(CURDIR)/bin
export PATH := $(TOOLS_BIN):$(PATH)

.PHONY: install-tools
install-tools:
	@mkdir -p $(TOOLS_BIN)
	@echo "Installing tools to $(TOOLS_BIN)..."
	@GOBIN=$(TOOLS_BIN) go generate -tags tools ./tools.go

.PHONY: clean-tools
clean-tools:
	@rm -rf $(TOOLS_BIN)

.PHONY: test
test: install-tools
	go test ./...

.PHONY: lint
lint: install-tools
	golangci-lint run

.PHONY: fmt
fmt: install-tools
	goimports -w .
```

### 4. .gitignoreの設定

```gitignore
# プロジェクト専用ツールバイナリ
/bin/

# Go関連
*.exe
*.exe~
*.dll
*.so
*.dylib
*.test
*.out
go.work
go.work.sum
```

## 運用方法

### 新しいツールの追加

1. `tools.go` の `import` セクションに追加
2. `go mod tidy` を実行
3. `make tools` でインストール

```go
import (
	_ "golang.org/x/tools/cmd/goimports"
	_ "github.com/golangci/golangci-lint/cmd/golangci-lint"
	_ "github.com/new-tool/cmd/newtool"  // 新しいツール
)
```

### ツールのバージョン更新

```bash
# 全ツールを最新版に更新
make tools-update

# 特定のツールのみ更新
go get -u github.com/golangci/golangci-lint/cmd/golangci-lint
go mod tidy
make tools
```

### 初回セットアップ（新メンバー向け）

```bash
# プロジェクトクローン後
git clone <repository>
cd <project>

# ツールインストール
make install-tools

# 準備完了
make test
make lint
```

## CI/CD設定例

### GitHub Actions

```yaml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - uses: actions/setup-go@v4
      with:
        go-version: '1.21'
        
    - name: Install tools
      run: make install-tools
      
    - name: Run tests
      run: make test
      
    - name: Run linter
      run: make lint
```

## よくある問題と対処法

### Q: ツールのインストールが毎回実行される

**A**: `//go:generate` は変更がなければスキップされる。強制実行される場合は以下を確認：
- `go.mod` が最新か
- キャッシュが破損していないか（`go clean -cache`）

### Q: プロジェクト専用バイナリとグローバルインストールどちらが良い？

**A**: プロジェクト専用バイナリを推奨：
- 複数プロジェクト間でのバージョン競合を回避
- CIでの再現性が高い
- グローバル環境を汚染しない

### Q: tools.goファイルが通常のビルドに影響しないか？

**A**: `//go:build tools` により通常のビルドから除外される。影響しない。

## ベストプラクティス

1. **バージョン固定**: 本番環境と開発環境で同じツールバージョンを使用
2. **定期更新**: 月次でツールバージョンを見直し
3. **最小構成**: 本当に必要なツールのみ追加
4. **ドキュメント化**: README.mdに `make install-tools` の手順を記載
5. **チーム共有**: ツール追加時はチームに周知

この指示書に従うことで、Go プロジェクトでの開発ツール管理が大幅に効率化され、チーム開発での生産性向上が期待できる。