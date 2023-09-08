To familiarize yourself with a compositor you can start with `examples` directory. It includes example applications that use ffmpeg and ffplay to simulate compositor inputs and outputs.

Running examples requires:

- [Rust](https://www.rust-lang.org/tools/install)
- [FFmpeg 6.0](https://ffmpeg.org/download.html)

You can run an example by running:

```console
cargo run --release --example <example_name>
```

> For better performance, run examples with `--release` option. [Learn more](https://doc.rust-lang.org/book/ch14-01-release-profiles.html)

