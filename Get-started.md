## Get started

To familiarize yourself with a compositor you can start with `examples` directory. It includes example applications that use ffmpeg and ffplay to simulate compositor inputs and outputs. For a more detailed explanation of some of the terms used in this documentation, you can check [this page](https://github.com/membraneframework/video_compositor/wiki/Main-concepts).

Running examples requires:

- [Rust](https://www.rust-lang.org/tools/install)
- [FFmpeg 6.0](https://ffmpeg.org/download.html)

You can launch an example by running:

```console
cargo run --release --example <example_name>
```

> For better performance, run examples with `--release` option. [Learn more](https://doc.rust-lang.org/book/ch14-01-release-profiles.html)

## How to read/modify examples?

You do not need to know Rust to run or modify our examples. When you open one of the **\*.rs** files from the `examples` directory, you will see:
- `main` function that starts the compositor and spawns a new thread for client code.
- `start_example_client_code` function that starts (after some delay) a code that would normally come from a client application. In our case, it's responsible for:
  - Sending HTTP requests that start/configure compositor instance.
  - Starting `ffplay` process that listens on a specific port for the compositor output stream.
  - Starting `ffmpeg` processes that send an example stream to the compositor inputs.

Example requests that we are sending from client code are defined using `json!` macro. It supports everything that normal JSON syntax does, so you can modify those examples without any Rust-specific knowledge.

## Example step by step walkthrough

> Based on [simple_ffmpeg](https://github.com/membraneframework/video_compositor/blob/master/examples/simple_ffmpeg.rs) example 

```rust
    common::post(&json!({
        "type": "init",
        "framerate": FRAMERATE,
        "web_renderer": {
            "init": false
        },
    }))?;
```

Init request that starts compositor, provides basic configuration options that can't be changed dynamically, for example, whether web renderer support should be enabled.

```rust
    let output_sdp = write_example_sdp_file("127.0.0.1", 8002)?;
    Command::new("ffplay")
        .args(["-protocol_whitelist", "file,rtp,udp", &output_sdp])
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .spawn()?;
```

Run `ffplay` that will listen on port 8002 for an output stream from the compositor. Port is defined in SDP file. Using `ffplay` is just an example, you can use any other tool that can read an RTP stream.

```rust
    common::post(&json!({
        "type": "register",
        "entity_type": "output_stream",
        "output_id": "output_1",
        "port": 8002,
        "ip": "127.0.0.1",
        "resolution": {
            "width": VIDEO_RESOLUTION.width,
            "height": VIDEO_RESOLUTION.height,
        },
        "encoder_settings": {
            "preset": "medium"
        }
    }))?;
```
Register output stream. We are telling the compositor that it should send output stream `output_1` to the local port 8002 and what encoding options should be used.

At this point, the compositor does not have anything configured to send to the `output_1`. It needs to be used in scene definition to start sending frames.

```rust
    common::post(&json!({
        "type": "register",
        "entity_type": "input_stream",
        "input_id": "input_1",
        "port": 8004
    }))?;
```

Register input stream. We are telling the compositor that it should listen on port 8004 for an RTP stream.

If the compositor would receive frames at this point it would be ignored. The scene needs to be updated to use `input_1` before frames from that input are used to render the scene.

```rust
    let shader_source = include_str!("../compositor_render/examples/silly/silly.wgsl");
    common::post(&json!({
        "type": "register",
        "entity_type": "shader",
        "shader_id": "shader_example_1",
        "source": shader_source,
    }))?;
```

Register an example shader. This request compiles a shader on the server and prepares it for use in the scene. `source` field should include the entire source code of a shader, in our example `include_str!` is reading the content of **silly.wgsl** into string at compile time.

```rust
    common::post(&json!({
        "type": "update_scene",
        "nodes": [
            {
                "type": "shader",
                "node_id": "shader_node_1",
                "shader_id": "shader_example_1",
                "input_pads": [
                    "input_1",
                ],
                "resolution": { "width": VIDEO_RESOLUTION.width, "height": VIDEO_RESOLUTION.height },
            },
        ],
        "outputs": [
            {
                "output_id": "output_1",
                "input_pad": "shader_node_1"
            }
        ]
    }))?;
```

Define the main configuration of the processing pipeline. In the example:
- We have a single node (`shader_node_1`) that applies shader transformation on its inputs. In this case, that input is an RTP stream that we registered before.
- Previously registered output stream `output_1` will get frames from its input_pad `shader_node_1`.

If the pipeline was already started this change will be applied immediately. Otherwise, it constructs the entire processing pipeline but does not produce or consume any frames. Inputs and outputs used in the scene must be already registered when sending this request.

```rust
    common::post(&json!({
        "type": "start",
    }))?;
```

Starts the pipeline.

```rust
    Command::new("ffmpeg")
        .args(["-re", "-i"])
        .arg(sample_path)
        .args([
            "-an",
            "-c:v",
            "libx264",
            "-f",
            "rtp",
            "rtp://127.0.0.1:8004?rtcpport=8004",
        ])
        .spawn()?;
```

Start streaming example video over RTP to the local 8004 port, previously registered input `input_1`. You can start streaming at any point after the compositor input is registered, but if the pipeline is started and the stream has not reached the compositor yet, you might see a few black frames at the beginning.

