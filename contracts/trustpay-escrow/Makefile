WORKSPACE := $(abspath ../..)
WASM := $(WORKSPACE)/target/wasm32v1-none/release/trustpay_escrow.wasm

.PHONY: all build test check-wasm fmt clean
all: build

build:
	cargo build --locked --release --target wasm32v1-none
	@ls -l "$(WASM)"

test:
	cargo test --locked

check-wasm: build
	node "$(WORKSPACE)/frontend/check-escrow-wasm.mts" "$(WASM)"

fmt:
	cargo fmt --all

clean:
	cargo clean
