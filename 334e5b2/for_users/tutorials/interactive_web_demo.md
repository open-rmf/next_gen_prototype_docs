---
orphan: true
---

# Interactive Web Demonstration

<video src="https://raw.githubusercontent.com/open-rmf/next_gen_prototype_docs/media/media/interactive_web_demo.mp4" controls width="100%"></video>

Launch the fully standalone path server dashboard:

```bash
docker run --rm \
  --name next_gen_prototype \
  -p 8080:8080 \
  ros2_rust_base:jazzy \
  bash -c "source /nav2_traffic_ws/install/setup.bash && ros2 launch rmf_path_server_demo demo.launch.py"
```

1. Open `http://localhost:8080` in your web browser.
2. Click **Add Robot** to drop active participants onto the canvas.
3. Select a robot and click a cell to place its goal.
4. Click **Send Scenario** to observe multi-agent trajectory generation and live execution progress.

:::{seealso}
Part of the **For Users** guide.
:::
