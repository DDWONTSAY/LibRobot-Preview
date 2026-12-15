# LibRobot

LibRobot is a Windows simulator for humanoid robots. Give the robot a command, watch it plan a route, and compare the target and simulated angles at each joint. You can also design two-handed tasks and measure work cycles without connecting a robot.

**[Download v0.20.0 for Windows x64](https://github.com/DDWONTSAY/LibRobot-Preview/releases/download/v0.20.0/LibRobot-v0.20.0-win-x64-en-docs.zip)** · [Release notes and SHA-256](https://github.com/DDWONTSAY/LibRobot-Preview/releases/tag/v0.20.0)

This package includes English documentation. The app, commands, and sample data are in Simplified Chinese. The guide pairs each English instruction with the label you’ll see on screen.

![LibRobot showing the 3D humanoid, command input, and action queue](console.png)

## Help improve LibRobot

We need your feedback to make LibRobot more useful. [Open an issue](https://github.com/DDWONTSAY/LibRobot-Preview/issues/new) in English or Chinese to report a bug, suggest a feature, or offer help with testing or translation.

- **Trying the preview?** Tell us what you tried, what you expected, and what happened. For bugs, include your LibRobot and Windows versions and the steps to reproduce the problem.
- **Working in robotics or industrial engineering?** Describe a task you want to simulate, a motion that looks unrealistic, or a step missing from the workflow.

Issues are public. Please use fictional examples and leave out personal information, workplace footage, and confidential production data.

## Run the preview

1. Check that your PC has .NET Framework 4.6.2 or later and the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
2. Compare the ZIP’s SHA-256 with the value on the release page. The executable is unsigned, so Windows may show an unknown publisher warning. Follow your device’s security policy.
3. Extract the ZIP and double-click `LibRobot.exe`.

## Try your first command

1. Select **Front** (正面), then the **?** in the upper right. Choose **Walk three steps and wave** (走三步后挥手). Review the action queue on the right. The robot waits for you to start.
2. Select **Execute** (执行指令). The robot takes three steps and waves its right hand. Left and right refer to the robot’s perspective. Expand **Joint feedback** (关节反馈) to compare target and simulated angles.
3. Open **Mini World** (微型世界) with the default layout. Paste `双手搬运蓝件到 A 区` into the command box to carry the blue part to Zone A with both hands. Set the speed to **12×**, select **Execute**, then **Follow** (跟随) to watch the robot pick up, carry, and place the part.

## Compare two routes

In Mini World, return to the starting point (回起点). Export any custom layout you want to keep. Choose **Edit scene** (编辑场景) → **Import JSON** (导入 JSON), open a file from the `samples` folder, and select **Apply layout** (应用布局). Select Zone B to preview the route without moving the robot.

| Sample | What to look for |
| --- | --- |
| [scene-open.json](samples/scene-open.json) | The bin is out of the way. The robot can go straight to Zone B. |
| [scene-closed.json](samples/scene-closed.json) | The bins block the aisle. The planner reports that no route is available. Move one bin and try again. |

Applying a layout resets the parts and saves the layout locally when possible. To restore the original scene, select **Restore defaults** (恢复默认布局), then **Apply layout**.

## Explore industrial workflows

- **Two-handed tasks.** In **Industrial operations** (工业作业), select **Step** (单步) to see how the hands work together. The default task takes 17 MOD. At 0.129 seconds per MOD, that gives a standard time of 2.193 seconds.
- **Inspection checklist.** Choose **Import task** (导入作业), open [inspection.csv](samples/inspection.csv), and select **Validate and load** (校验并加载). Checking the part number, inspecting the surface, and recording the result take 10 seconds in total, excluding time spent waiting for confirmation. The checklist provides prompts and timing only.
- **Cycle measurement.** Open **Field analysis** (现场分析), select **Start analysis** (开始分析), and select **Finish** (结束) after about seven seconds. The built-in synthetic example should yield a cycle of about four seconds. No camera is required.

## Limits and local data

LibRobot recognizes a fixed set of Chinese commands. It simulates motion locally and has not been tested on physical robots. It cannot control hardware. The planner uses a known, static layout. Its simplified balance and collision estimates cannot establish whether a real motion is safe. Some views switch to 2D when WebGL is unavailable.

Camera access requires your permission. Pose estimation runs locally. Review zone entries, hand assignments, and occlusions before using a cycle estimate. Wrist tracks alone cannot confirm that a task was completed.

Export records you want to keep before leaving a page. Check task details and trajectory data before sharing exports. The app stores its settings under `%LOCALAPPDATA%\LibRobot`.

## License

All rights reserved for LibRobot’s own software and materials. This preview does not grant an open-source license. Third-party components retain their [respective licenses and notices](THIRD_PARTY.md).
