chmod 700 /Users/$USER/.hermes
chown -R $USER:staff /Users/$USER/.hermes

# building the libsignal_ini.so...
docker run --rm -it \
  --platform linux/arm64 \
  -v "$HOME/.hermes:/opt/hermes" \
  ubuntu:24.04 bash
apt update
apt install -y \
  git \
  curl \
  build-essential \
  pkg-config \
  clang \
  cmake \
  unzip \
  zip \
  protobuf-compiler
#install rust
curl https://sh.rustup.rs -sSf | sh
source ~/.cargo/env
rustc --version
cargo --version
#clone and build libsignal
cd /opt
git clone https://github.com/signalapp/libsignal.git
cd libsignal
git checkout v0.96.3
rustup target add aarch64-unknown-linux-gnu
cargo build \
  --release \
  --target aarch64-unknown-linux-gnu
cargo build --target aarch64-unknown-linux-gnu --release -p libsignal-jni
cp $(find target -name "*signal*jni.so") /opt/hermes
